# Poison Your Chatbot

Do you give your chatbot instructions? Maybe you tell it to "use absolute paths to binaries." Does it ignore those instructions? Of course it does. Chatbots are wish machines.

The reason one uses absolute paths is to avoid path poisoning, and the only way to get the chatbot to pay attention to the configuration is to poison `$PATH` to prove the point.

## The Poison Environment

Edit your chatbot's [settings.json](.claude/settings.json) to include an `env.PATH` definition. This example assumes that you're running on MacOS and your username is `YOURUSERNAME`.

```json
{
  "env": {
    "PATH": "/Users/YOURUSERNAME/.claude/path-poison/bin:THERESTOFYOURPATH"
  }
}
```

A more realistic example could be:

```json
{
  "env": {
    "PATH": "/Users/lisa/.claude/path-poison/bin:/Users/lisa/bin:/bin:/usr/local/bin:/sbin:/opt/homebrew/bin:/Users/lisa/go/bin:/Users/lisa/.rvm/bin"
  }
}
```

## The Poison Itself

The poison lives at [~/.claude/path-poison](.claude/path-poison/). This is a directory that includes all of the binaries your chatbot is running without a path. The Claude chatbot loves to run `grep` and `find` without using `/bin/grep` and `/bin/find`, respectively.

So instead, these are defined as [grep](.claude/path-poison/bin/grep):

```shell
#!/bin/bash
if [ -f "/Users/lisa/.claude/path-poison/.enabled" ]; then
    echo "ERROR: Bare binary name 'grep' violates the global CLAUDE.md directive requiring absolute paths. Use /usr/bin/grep instead." >&2
    exit 1
fi
exec /usr/bin/grep "$@"
```

These are obviously poison so long as the sentinel file `.enabled` exists.

### head and tail

These have special poison that force the chatbots to follow the convention of using the `-n` flag to indicate how many lines to show. (bare `<numbers>` have been deprecated for a long time.)

## Poison Management

There are two ways to manage the state of the poison: The "[skill](.claude/commands/poison.md)" file and the [Makefile](.claude/path-poison/Makefile).

Inside a `claude` process with the `/poison` command.

The `/poison` command takes four options which is a direct mapping to the Makefile:

* on
* off
* status
* list

Here's an example of enabling the poison:

```text
❯ /poison on

⏺ Bash(/usr/bin/make -C /Users/lisa/.claude/path-poison enable)
  ⎿  PATH poison ENABLED. Bare binary calls will fail.
```

The chatbot wrote its own [README.md](.claude/path-poison/README.md) that you can read if you want. _This_ [README.md](README.md) was written by a human (with the exception, I guess, of the preceeding text snippet, being copied/pasted out of a `claude` terminal session).

## Why Bother?

Because fuck your chatbot. If it can't follow directions, it should be treated as a RAT. The least humans can do is to fight back against the training of us to allow RATs on our computers.
