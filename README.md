# session-sync

[日本語](README.ja.md)

A Claude Code plugin that asks your other running sessions for their status and puts the answers in one summary. Useful when you work in several sessions in parallel.

## Install

```
/plugin marketplace add rickhagi/code-learning
/plugin install session-sync@rickhagi
```

## Usage

```
/session-sync:sync <topic>   # ask the sessions whose names relate to the topic
/session-sync:sync           # show the list of sessions and choose which to ask
```

Each session is asked for three things: its goal, what has been decided, and what is left to do.

## Behavior

- Runs only when you type the command.
- Asks the other sessions not to change their work, and not to include secrets. These are requests in a message, not an enforced restriction.
- Skips busy sessions unless you name them.
- Each session that receives the request uses tokens to answer it.

## Note

The skill instructions are written in Japanese. It needs a Claude Code version with cross-session messaging.

## License

[MIT](LICENSE)
