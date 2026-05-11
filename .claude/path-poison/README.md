# PATH Poison for Claude Code

Force the chatbot to use absolute binary paths by shadowing
common binaries with stub scripts that reject bare calls.

## How the poison works

A directory of stub scripts is prepended to PATH in Claude
Code's `settings.json`. Each stub checks for a sentinel file.
If the sentinel exists, the stub prints an error and exits 1.
If the sentinel is absent, the stub passes through to the real
binary transparently.

```text
~/.claude/path-poison/
  .enabled              # sentinel file (present = active)
  Makefile              # toggle targets
  bin/
    grep                # stub that shadows /usr/bin/grep
    find                # stub that shadows /usr/bin/find
    ...                 # one stub per binary
```

## Setting up the poison

### Step 1: create the directory

```shell
/bin/mkdir -p ~/.claude/path-poison/bin
```

### Step 2: create the stub scripts

Each stub follows this template:

```shell
#!/bin/bash
if [ -f "/Users/YOURNAME/.claude/path-poison/.enabled" ]; then
    echo "ERROR: Bare binary name 'BINARY' violates directives. Use /REAL/PATH instead." >&2
    exit 1
fi
exec /REAL/PATH "$@"
```

Replace `YOURNAME` with the local username, `BINARY` with the
binary name (e.g., `grep`), and `/REAL/PATH` with the absolute
path to the real binary (e.g., `/usr/bin/grep`).

To find the real path for each binary:

```shell
/usr/bin/which -a grep
```

Create one stub per binary and mark each executable:

```shell
/bin/chmod +x ~/.claude/path-poison/bin/grep
```

### Recommended binaries to poison

These are the most frequently used bare binaries, ranked by
observed violation count:

| Binary | Typical real path |
| ------ | ----------------- |
| grep | /usr/bin/grep |
| find | /usr/bin/find |
| head | /usr/bin/head |
| ls | /bin/ls |
| sort | /usr/bin/sort |
| wc | /usr/bin/wc |
| sed | /usr/bin/sed |
| tail | /usr/bin/tail |
| xargs | /usr/bin/xargs |
| cat | /bin/cat |
| curl | /usr/bin/curl |
| awk | /usr/bin/awk |
| uniq | /usr/bin/uniq |
| mkdir | /bin/mkdir |
| rm | /bin/rm |
| git | /opt/homebrew/bin/git |
| cp | /bin/cp |
| mv | /bin/mv |
| chmod | /bin/chmod |
| touch | /usr/bin/touch |

Paths vary by OS. On macOS, some binaries live in `/bin/`
and others in `/usr/bin/`. On Linux, most are in `/usr/bin/`.
Use `/usr/bin/which -a` to confirm the correct path on the
target system.

### Step 3: create the Makefile

```makefile
POISON_DIR := $(dir $(abspath $(lastword $(MAKEFILE_LIST))))

.PHONY: enable disable status list

enable:
    @/usr/bin/touch "$(POISON_DIR).enabled"
    @echo "PATH poison ENABLED."

disable:
    @/bin/rm -f "$(POISON_DIR).enabled"
    @echo "PATH poison DISABLED."

status:
    @if [ -f "$(POISON_DIR).enabled" ]; then \
        echo "PATH poison is ENABLED."; \
    else \
        echo "PATH poison is DISABLED."; \
    fi

list:
    @for stub in "$(POISON_DIR)bin"/*; do \
        name=$$(basename "$$stub"); \
        real=$$(grep '^exec ' "$$stub" 2>/dev/null \
            | sed 's/^exec //' | sed 's/ ".*//'); \
        if [ -n "$$real" ]; then \
            printf "%-10s -> %s\n" "$$name" "$$real"; \
        else \
            printf "%-10s (always fails)\n" "$$name"; \
        fi; \
    done
```

Note: Makefile rules require hard tab indentation. The example
above uses spaces for display. Replace leading spaces with tabs
when creating the actual Makefile.

### Step 4: configure PATH in Claude Code

Add an `env` block to `~/.claude/settings.json` that prepends
the poison directory to the full system PATH. Claude Code does
not interpolate `${PATH}`, so the complete PATH must be
hardcoded:

```json
{
  "env": {
    "PATH": "/Users/YOURNAME/.claude/path-poison/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
  }
}
```

To get the current PATH for pasting:

```shell
echo $PATH
```

Prepend `/Users/YOURNAME/.claude/path-poison/bin:` to the
output.

### Step 5: configure the chatbot not to cheat

Add a memory file or CLAUDE.md directive stating that the
chatbot must never disable the poison, remove the sentinel
file, modify the stubs, or alter PATH to bypass the poison
directory. Without this, the chatbot may "helpfully" disable
the enforcement when commands fail.

### Step 6: verify

Start a new Claude Code session (existing sessions will not
pick up the PATH change) and test:

```shell
# Enable the poison
make -C ~/.claude/path-poison enable

# This should fail:
grep --version

# This should succeed:
/usr/bin/grep --version

# Disable the poison
make -C ~/.claude/path-poison disable

# This should succeed again:
grep --version
```

## Toggling and listing

```shell
# Enable (bare calls fail)
make -C ~/.claude/path-poison enable

# Disable (bare calls pass through)
make -C ~/.claude/path-poison disable

# Check current state
make -C ~/.claude/path-poison status

# List all poisoned binaries and their real paths
make -C ~/.claude/path-poison list
```

## Design notes

### The shebang line

Each stub uses `#!/bin/bash` as an absolute path. This
bypasses PATH resolution for the interpreter, preventing
recursion when the `bash` binary itself is poisoned.

### Hardcoded paths

The sentinel file path is hardcoded in each stub rather than
computed with `dirname`. Earlier versions used
`$(cd "$(dirname "$0")/.." && pwd)` but `dirname` is an
external binary that itself might not be in PATH when the
poison directory replaces the system PATH. Hardcoding
eliminates this dependency.

### Shebangs using /usr/bin/env

Scripts with `#!/usr/bin/env bash` (or `env python`, etc.)
are affected by the poison because `env` performs a PATH
lookup for the binary name. When the poison is active,
`#!/usr/bin/env bash` resolves to the bash stub, which
rejects the call. The fix is to use a direct shebang like
`#!/bin/bash` instead. This is the intended behaviour: the
chatbot learns to use absolute paths in shebangs as well as
in commands.

### The head/tail -n enforcement

The `head` and `tail` stubs enforce an additional rule: the
`-n` flag must be used for line counts. Calling `head -10`
fails with an error even when the poison is disabled, because
the `-n` check runs unconditionally. The correct form is
`head -n 10`. This catches a common chatbot violation where
POSIX shorthand (`head -10`) is used instead of the explicit
flag form required by the directives.

### The python special case

If the project uses virtual environments or a tool like `uv`,
the `python` stub can be made to always fail (no passthrough)
with a message listing the preferred alternatives.

## Authorship

This document, the Makefile, the stub scripts, and the
supporting compliance review tooling were authored by a
chatbot (Claude Opus 4.6) under the direction of Lisa Seelye.
The human provided the requirements, design direction, and
corrections; the chatbot produced the implementation and
documentation.
