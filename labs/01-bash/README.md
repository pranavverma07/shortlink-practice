# Lab 01: Bash tooling

## Goal

A small library of Bash scripts that you will reuse in every later lab: a tool
checker, a "wait until ready" helper, a sample log generator, and a log report.
All scripts must pass ShellCheck with no warnings.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| Bash manual | [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | Keep it open as your reference |
| Quoting | [Quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html) | Single vs double quotes, why `"$var"` matters |
| Expansion | [Shell Parameter Expansion](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html) | `${var:-default}`, `${var:?msg}`, `${var#prefix}`, `${var%suffix}` |
| Conditionals | [Conditional Constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html) | `case`, `[[ ]]`, `=~` |
| Arrays | [Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html) | Indexed and associative arrays, `"${arr[@]}"` |
| Redirection | [Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) | Order of `>file 2>&1`, here documents |
| Exit status | [Exit Status](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html) | 0, 1, 2, 126, 127, 128+N |
| `set` | [The Set Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) | `-e`, `-u`, `-o pipefail`, `-x` |
| Builtins | [Bourne Shell Builtins](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html) | `getopts`, `trap`, `read`, `shift` |
| `set -e` caveats | [BashFAQ/105](https://mywiki.wooledge.org/BashFAQ/105) (community wiki) | When `set -e` does **not** stop the script |
| Common mistakes | [BashPitfalls](https://mywiki.wooledge.org/BashPitfalls) (community wiki) | Read items 1 to 20 |
| Style | [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html) | Function naming, `main`, `local` |
| Linting | [ShellCheck wiki](https://www.shellcheck.net/wiki/) | Look up every SC code you get |
| awk | [GNU awk User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html) | Chapters on patterns, actions, arrays |
| jq | [jq manual](https://jqlang.org/manual/) | Filters, `select`, `group_by`, `-r`, `-c` |
| curl | [curl man page](https://curl.se/docs/manpage.html) | `-s`, `-f`, `-o`, `-w '%{http_code}'`, `--max-time` |

## Tasks

Every script must:

- start with a `#!/usr/bin/env bash` shebang and `set -euo pipefail`
- have a `main` function called at the bottom with `main "$@"`
- print a usage message for `-h` and exit 0
- print a usage message to **stderr** and exit 2 for an unknown option
- write diagnostics to stderr and data to stdout
- be executable (`chmod +x`), and the executable bit must be committed in Git

### 1. `scripts/lib/common.sh`

A file that is sourced, not executed. Provide functions:

- `log_info`, `log_warn`, `log_error`: print `<UTC ISO timestamp> <LEVEL> <message>` to
  stderr
- `die`: log an error and exit with a given code (default 1)
- `require_cmd`: exit with a clear message if a command is not on `PATH`

Make other scripts find this file relative to their own location, not relative to the
current directory. (Search the Bash manual for `BASH_SOURCE`.)

### 2. `scripts/check-tools.sh`

- With no arguments, checks this project's tool list: `git docker python3 aws kubectl
  kind jq curl shellcheck`.
- With arguments, checks only the tools named.
- For each tool, prints `OK      <tool>  <path>` or `MISSING <tool>`.
- Exits 0 if all are present, 1 if any are missing, and lists the missing ones in the
  last line of output.

### 3. `scripts/wait-for.sh`

Waits until an HTTP endpoint returns a 2xx status.

- Options: `-u URL` (required), `-t TIMEOUT_SECONDS` (default 30),
  `-i INTERVAL_SECONDS` (default 1).
- Each attempt uses `curl` with its own per-request timeout.
- Exits 0 as soon as the URL responds with 2xx. Exits 1 after the timeout, printing
  how many attempts were made and the last HTTP status (or "no response").
- Validates that `-t` and `-i` are positive integers.

### 4. `scripts/gen-sample-logs.sh`

Generates fake access log lines in the format described in
[SPEC.md, Logging](../../docs/SPEC.md#logging), so that you have data to analyze
before the real application exists.

- Option `-n COUNT` (default 100). One JSON object per line on stdout.
- Paths are a weighted mix: mostly `/<random code>`, some `/api/links`, some
  `/healthz`. Statuses are mostly 302 and 200, with some 404, 400 and a few 500.
- `duration_ms` is a random integer, with 500s noticeably slower than the rest.
- Use `$RANDOM` and `printf`. Build the JSON with `printf` or with `jq -n`, and make
  sure the output is valid JSON.

### 5. `scripts/log-report.sh`

Reads access log lines from a file (`-f FILE`) or from stdin if `-f` is absent.

Prints:

1. Total number of requests
2. Count per status code, sorted by count, descending
3. Top N paths (`-n N`, default 5), excluding `/healthz`
4. Error rate: percentage of 5xx responses, to one decimal place
5. p95 of `duration_ms` (nearest-rank method; look it up)

Write it twice: once with `jq` doing the parsing and once with `awk` only (no `jq`),
in a separate function selected by `--engine jq|awk`. Both engines must produce
identical output for the same input. `getopts` does not handle long options; decide
how you will parse `--engine` and record the decision in your journal.

### 6. Cleanup with `trap`

`log-report.sh` must create its working files with `mktemp` and remove them on exit,
including when you press Ctrl-C. Prove it by adding a `sleep` temporarily, pressing
Ctrl-C, and checking `/tmp`.

## Acceptance checks

```bash
shellcheck scripts/*.sh scripts/lib/*.sh          # no output, exit 0

scripts/check-tools.sh; echo "exit=$?"            # exit=0
scripts/check-tools.sh git nope-tool; echo "exit=$?"   # MISSING nope-tool, exit=1
scripts/check-tools.sh -z; echo "exit=$?"          # usage on stderr, exit=2

scripts/wait-for.sh -u http://localhost:9000 -t 3; echo "exit=$?"   # ~3s, exit=1
(sleep 2; python3 -m http.server 9000 >/dev/null 2>&1) &
scripts/wait-for.sh -u http://localhost:9000 -t 10; echo "exit=$?"  # exit=0
kill %1

scripts/gen-sample-logs.sh -n 1000 > /tmp/access.log
wc -l < /tmp/access.log                            # 1000
jq -e . /tmp/access.log > /dev/null && echo valid  # valid

scripts/log-report.sh -f /tmp/access.log -n 3
scripts/log-report.sh -n 3 < /tmp/access.log       # same output as above
diff <(scripts/log-report.sh --engine jq  -f /tmp/access.log) \
     <(scripts/log-report.sh --engine awk -f /tmp/access.log) && echo identical

git ls-files -s scripts/                           # mode 100755 for each script
```

## Break it

Do each of these, observe, and record the result in your journal. Revert afterwards.

1. Remove `-o pipefail`, then make the first command of a pipeline fail
   (`false | true`). Does the script stop?
2. Call a function that contains a failing command inside an `if` condition. Does
   `set -e` stop the script? Find the explanation in the Bash manual.
3. Write `local result=$(false)` and check `$?` on the next line. Then split it into
   `local result` and `result=$(false)`. What changed, and which ShellCheck code warns
   about it?
4. Create a file named `my log.txt` and pass it to `-f` with the variable unquoted
   somewhere in your script.
5. Save a script with CRLF line endings and run it. Read the exact error.

## Self-check questions

1. What is the difference between `"$@"` and `"$*"`?
2. What is the difference between `cmd >file 2>&1` and `cmd 2>&1 >file`?
3. What does exit code 127 mean? 126? 130?
4. Why is `[[ ]]` preferred over `[ ]` in Bash, and when must you still use `[ ]`?
5. Why must a sourced library not call `exit` in most cases, and why is `die` an
   exception?
6. What does `trap ... EXIT` catch that `trap ... INT` alone does not?
