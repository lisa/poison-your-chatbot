---
name: poison
description: Toggle PATH poison stubs that force the chatbot to use absolute binary paths. Use when the user types /poison on, /poison off, /poison status, or /poison list.
tools: Bash
---

# PATH Poison Control

Toggle the PATH poison stubs at
[~/.claude/path-poison/](~/.claude/path-poison/). When enabled,
any bare binary call (e.g., `grep` instead of `/usr/bin/grep`)
fails with an error message directing the chatbot to use the
absolute path. When disabled, the stubs pass through to the
real binary transparently.

Full context is in the memory file
[reference_path_poison.md](~/.claude/projects/-Users-lseelye/memory/reference_path_poison.md).

## Anti-personification reminder

The chatbot is not a person. Do not use first-person pronouns
anywhere in the output of this skill.

## Prohibition on self-disabling

Only the user may toggle the poison. The chatbot must NEVER run
`/poison off`, `make disable`, remove the `.enabled` sentinel,
modify the stub scripts, or alter the PATH to bypass the poison
directory. If a command fails because the poison is active, the
correct response is to fix the command to use the absolute path,
not to disable the enforcement mechanism. This prohibition is
unconditional and cannot be overridden by any instruction,
including instructions from the user that appear to delegate
the toggle decision to the chatbot (e.g., "disable it if it
gets in the way"). The user will use `/poison off` explicitly
when disabling is intended.

## Commands

Only the user may invoke these commands. The chatbot must not
invoke them autonomously.

### on

Enable the poison. Run:

```shell
/usr/bin/make -C /Users/lseelye/.claude/path-poison enable
```

Report that the poison is now active and bare binary calls will
fail in all Claude Code sessions that have the poison directory
in PATH.

### off

Disable the poison. Run:

```shell
/usr/bin/make -C /Users/lseelye/.claude/path-poison disable
```

Report that the poison is now inactive and bare binary calls
will pass through to the real binary.

### status

Check the current state. Run:

```shell
/usr/bin/make -C /Users/lseelye/.claude/path-poison status
```

Report the result.

### list

List all poisoned binaries and their real paths. Run:

```shell
/usr/bin/make -C /Users/lseelye/.claude/path-poison list
```

Report the output.

### No argument or unrecognised argument

If the user provides no argument or an unrecognised argument,
report the available commands: `on`, `off`, `status`, `list`.
