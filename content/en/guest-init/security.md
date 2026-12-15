---
title: "Security"
weight: 30
---

# Security {#security}

## Input and writes {#input-and-writes}

- Every fetch and file read has a size cap, and redirects are refused.
- Every write goes through an `os.Root` confined under `--root`: absolute,
  cleaned paths only, `..` and symlink escapes are refused, targets that are
  symlinks or directories are refused, and writes are atomic.
- Under `--root /` the root is the whole system, so "inside the root" is no
  protection against a symlink that points elsewhere in it. What is guaranteed
  there:
  - `authorized_keys`: no component from the user's home directory down may be
    a symlink, or the user is refused. A missing home directory is created
    owned by the user, mode 0755. The home is then opened as its own `os.Root`,
    so a process of that user swapping `~/.ssh` for a link cannot redirect the
    mkdir, read, write and chown.
  - `file` blocks: the final component may not be a symlink. Intermediate
    symlinks are followed as long as they stay inside `--root`. That is not a
    privilege boundary: user data can already run any command as root, so
    `file` has the same authority as `run`.
- Metadata values are never interpolated into a shell command, and hostnames
  and user names are validated.
- The parsers are fuzzed (`FuzzParse`, `FuzzParseMeta`, `FuzzOpenImage`), with
  the corpus committed. CI runs `govulncheck`, `go test -race` and a
  cross-build matrix.

## Evaluation budget {#budget}

Evaluating a `#guest-init` document is bounded, because it happens first, at
every boot, before the once-only steps. Each parse has one evaluation budget of
16 MiB. Every value that evaluation produces (a template part, a local, a
collection element, a function result, one iteration of a `for`) is charged its
size plus 256 bytes, and past the total the document is refused. One value is
capped at 2 MiB.

- `format` and `formatlist` refuse any width or precision above 4096;
  `setproduct` refuses more than 4096 elements; `replace`, `regex_replace`,
  `indent` and `join` are charged from their arguments.
- Unused locals count too, and the arguments of every function call and
  operator are charged before the call.
- Numbers are arbitrary precision (`1e30000000` is a 10-byte literal that
  prints 30 million digits). A number beyond the float64 range is refused, and
  a number is charged for the digits it prints.
- `regex`, `regexall` and `regex_replace` refuse a pattern over 512 bytes or a
  subject over 64 KiB, and the sum of pattern length times subject length over
  all calls is capped at 2^26.

## Isolated child evaluator {#child}

The budget cannot meter a library call that does unbounded work before it has a
result. The evaluation therefore runs in a child process: the agent's own
binary, through the hidden `config-eval` subcommand, with the document on stdin
and the evaluated result as JSON on stdout. The child runs under:

- `RLIMIT_CPU` of 5 s (hard limit 6 s);
- `RLIMIT_DATA` of 512 MiB (darwin does not enforce it) and a 256 MiB soft
  memory limit;
- an empty environment;
- a wall timeout of 8 s, after which it is killed by PID.

The parent reads at most 48 MiB from it and validates the result again as it
validated the document. A child that crashes, hangs, is killed or writes
garbage is an ordinary refusal. CI runs the tests on a real OpenBSD 7.9 VM,
where `RLIMIT_DATA` counts anonymous mappings.

## Bounds on boot time {#boot-time}

A document that fails to evaluate costs the `config` step alone. It is recorded
in `config.failed` and `config.evalfailed` before the metadata steps run, so
the hostname, host keys and authorized keys from the metadata are still
applied, and a later boot does not evaluate the document again.

- A `run` command that fails writes `config.failed` only: the document stays
  evaluable, so a hostname or key step retried at the next boot still sees it.
- A document the evaluator refuses (invalid, over a limit) is final at once.
- A failure that may be transient (the child cannot start, times out, is
  killed or writes garbage) is retried once in the same boot before it is
  recorded.

The evaluation adds at most 2 x (8 s + 1 s pipe grace) = 18 s to a boot.
