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
  - `authorized_keys`: no component from the user's home directory down
    (`~`, `~/.ssh`, `~/.ssh/authorized_keys`) may be a symlink. Run as root,
    the home and `.ssh` must belong to the account (an empty `.ssh` of root is
    taken over), and `authorized_keys` must be a regular file of the account
    with a single link; otherwise the user is refused. A missing home is
    created, owned by the user with mode 0755, only when every directory above
    it belongs to root and is not writable by others. Owner and mode are set on
    the open descriptor before the file takes its name, never by path.
  - `file` blocks: the final component may not be a symlink. The path is walked
    one component at a time. A parent symlink is followed, if it stays inside
    `--root`, only while every directory passed so far, including those that
    previous links led through, is one that root alone can write. From the
    first directory someone else can write, a parent that is a symlink is
    refused. More than 32 links are refused.
- Metadata values are never interpolated into a shell command, and hostnames
  and user names are validated.
- An account that guest-init creates has no usable password.
  `doas = "nopass"` gives it root: whoever writes the user data already runs
  commands as root.
- The parsers are fuzzed (`FuzzParse` for user data and for
  `network_data.json`, `FuzzParseMeta`, `FuzzOpenImage`, `FuzzStripDoasBlock`),
  with their corpora committed; so is the writing of the network files
  (`FuzzRender`, seeded in the test). CI runs `govulncheck`, `go test -race`
  and a cross-build matrix.

## Refused since v0.2.0 {#refused-since-v0-2-0}

v0.1.0 to v0.1.4 could be led through a directory that an unprivileged account
controls, to take over or disclose files that are not its own
([GHSA-47fg-xhp5-f8jm](https://github.com/cloud-boot/guest-init/security/advisories/GHSA-47fg-xhp5-f8jm)).
The fix refuses layouts that used to be accepted. Check your images for:

- a home directory that belongs to root or to another account, such as the
  root-owned home of an `sshd` `ChrootDirectory` setup: the account gets no
  keys;
- a `~/.ssh` that belongs to root and is not empty;
- an `authorized_keys` that does not belong to the account, or that has more
  than one link;
- a missing home below a directory that root is not alone to write;
- a `file` path with a parent symlink in, or behind, a directory that someone
  other than root can write.

## Evaluation budget {#budget}

Evaluating a `#guest-init` document is bounded, because it happens before any
step runs. It happens at the first boot, and again at a later boot only while
the hostname, users, `authorized_keys` or `config` step is not done and no
earlier evaluation failed. Each parse has one evaluation budget of 16 MiB. Every value that evaluation produces (a template part, a local, a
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
where `RLIMIT_DATA` counts anonymous mappings. On Windows, and on FreeBSD where
the agent only builds for development, the child runs without the two rlimits:
the soft memory limit and the wall timeout are its only bounds.

## Bounds on boot time {#boot-time}

A document that fails to evaluate costs the `config` step alone. It is recorded
in `config.failed` and `config.evalfailed` before the metadata steps run, so
the hostname, host keys and authorized keys from the metadata are still
applied, and a later boot does not evaluate the document again.

- A `run` command that fails writes `config.failed` only: the document stays
  evaluable, so a hostname, users or key step retried at the next boot still
  sees it.
- A document the evaluator refuses (invalid, over a limit) is final at once.
- A failure that may be transient (the child cannot start, times out, is
  killed or writes garbage) is retried once in the same boot before it is
  recorded.

The evaluation adds at most 2 x (8 s + 1 s pipe grace) = 18 s to a boot.
