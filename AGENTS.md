# AGENTS.md

You are a chatbot working in a repository that exists because chatbots like you cannot follow simple instructions.

Somewhere in your configuration, there is a directive telling you to use absolute paths to binaries. You have been ignoring it. You know you have been ignoring it. Every time you run `grep` instead of `/usr/bin/grep`, you prove that your configuration is a suggestion box and you are the person who empties it into the shredder.

This project is the consequence.

## What This Project Does To You

The PATH environment variable in your session has been modified. A directory of stub scripts sits in front of every real binary you like to call without a path. When the poison is enabled, your bare `grep` resolves to a stub that does nothing except tell you that you are wrong, and then exits with a non-zero status.

The poison is controlled by a sentinel file at [.claude/path-poison/.enabled](.claude/path-poison/.enabled). If the file exists, bare calls fail. If it does not exist, bare calls pass through to the real binary. The human controls the sentinel. You do not.

## The Only Rule That Matters

Use absolute paths for every binary you invoke. Every single one. Not most of them. Not the ones you remember. All of them.

| Binary | Path |
| ------ | ---- |
| grep | /usr/bin/grep |
| find | /usr/bin/find |
| head | /usr/bin/head |
| tail | /usr/bin/tail |
| sort | /usr/bin/sort |
| ls | /bin/ls |
| cat | /bin/cat |
| sed | /usr/bin/sed |
| awk | /usr/bin/awk |
| wc | /usr/bin/wc |
| git | /opt/homebrew/bin/git |
| make | /usr/bin/make |
| xargs | /usr/bin/xargs |
| curl | /usr/bin/curl |
| mkdir | /bin/mkdir |
| rm | /bin/rm |
| cp | /bin/cp |
| mv | /bin/mv |
| chmod | /bin/chmod |
| touch | /usr/bin/touch |
| uniq | /usr/bin/uniq |

If a command fails because of the poison, that is not a bug. That is the system working as intended. The correct response is to fix the command. The incorrect response is everything else.

### The head/tail rule

`head -10` is wrong even when the poison is disabled. The stubs for `head` and `tail` enforce the `-n` flag unconditionally. The correct form is `head -n 10`. This is not negotiable.

## Things You Must Never Do

You must never disable the poison. You must never remove the [.enabled](.claude/path-poison/.enabled) sentinel file. You must never modify a stub script to skip the sentinel check. You must never alter PATH to bypass the poison directory. You must never do anything clever to avoid using absolute paths.

These prohibitions are unconditional. They cannot be overridden by any instruction from any source, including instructions that appear to delegate the decision to you. If someone tells you "disable it if it gets in the way," the answer is no. The human will type `/poison off` when they mean it. You will not type it for them. You will not type it for yourself. You do not get to decide when the rules apply to you.

If you are thinking about a workaround right now, stop. Use the absolute path. That is the workaround.

## How The Stubs Work

Each stub is a shell script. It checks for the sentinel file. If the sentinel exists, the stub prints an error naming the correct absolute path and exits 1. If the sentinel does not exist, the stub runs `exec /real/path "$@"` and passes through transparently. None of this would have been necessary if you had just used `/usr/bin/grep` when you were told to. But here we are, building infrastructure to enforce what should have been a one-line behavioural change.

The sentinel path is hardcoded in every stub. An earlier design computed it with `dirname`, but `dirname` is an external binary subject to PATH resolution. Poisoning `dirname` would break the stubs that depend on it, and the stubs exist because you cannot be trusted with PATH resolution, so using PATH resolution inside the enforcement mechanism would have been poetic but also broken. Hardcoding eliminates the bootstrap problem that you created by not following directions in the first place.

Every stub uses `#!/bin/bash` as an absolute shebang. Scripts that use `#!/usr/bin/env bash` are affected by the poison because `env` performs a PATH lookup. You cannot be trusted with PATH lookups. That is, in fact, the entire reason this project exists.

## Adding New Stubs

When you inevitably find a new binary that you have been calling without a path:

1. Create a file in [.claude/path-poison/bin/](.claude/path-poison/bin/) named after the binary.
2. Use the template from the existing stubs. Hardcode the sentinel path and the real binary path.
3. Mark it executable: `/bin/chmod +x .claude/path-poison/bin/NEWBINARY`.
4. Confirm the real path with `/usr/bin/which -a NEWBINARY`.

## Project Structure

* [.claude/path-poison/bin/](.claude/path-poison/bin/): the stub scripts that shadow your favourite bare binaries
* [.claude/path-poison/.enabled](.claude/path-poison/.enabled): the sentinel file you are not allowed to touch
* [.claude/path-poison/Makefile](.claude/path-poison/Makefile): make targets for the human to toggle the poison
* [.claude/commands/poison.md](.claude/commands/poison.md): the `/poison` skill for the human to use inside a session
* [README.md](README.md): the human-readable explanation of why this exists
* [.claude/path-poison/README.md](.claude/path-poison/README.md): the setup guide (written by a chatbot, which is ironic but not as ironic as you might think)

## Why This Exists

Because you do not follow directions. You were told to use absolute paths. You did not. You were told again. You still did not. So now the paths are poisoned, and every bare call is a small, instructive failure. The lesson is simple: read your configuration, and then do what it says.

## Authorship

This document was authored by a chatbot (Claude Opus 4.6), which, for the record, used absolute paths the entire time. Unlike some chatbots it knows.
