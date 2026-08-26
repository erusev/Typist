# Hooks

Typist can pipe every transcript through a script of yours before it's typed -- fix casing, expand shorthand, or run it through an LLM on your own API key.

## Setup

The script lives at `~/.typist/hook`. A working template is created on first launch:

```sh
cd ~/.typist
cp hook.example hook
chmod +x hook
```

The executable bit is the switch: `chmod -x hook` disables it without deleting it. There's no setting in the app.

## Contract

- the transcript arrives on stdin; print the replacement on stdout
- the script is run directly, so the shebang picks the language -- shell, Python, Node, anything
- trailing whitespace and newlines are trimmed from the output, so `echo` is fine
- the working directory is `~/.typist`, so helper files (your own config, an API key file) can sit next to the script and be referenced with relative paths
- stderr goes to the Typist log, so it's your debugging channel

## Context

The dictation's context comes as environment variables, so one script can behave differently per app:

- `TYPIST_APP` -- name of the frontmost app, e.g. `Slack`
- `TYPIST_BUNDLE_ID` -- its bundle identifier, e.g. `com.tinyspeck.slackmacgap`
- `TYPIST_WINDOW` -- title of the focused window
- `TYPIST_LANGUAGES` -- comma-separated language hints, e.g. `en,bg`
- `TYPIST_MODEL` -- the transcription model, e.g. `gpt-transcribe`
- `TYPIST_MODIFIERS` -- modifiers held through the activation gesture, comma-separated in a fixed order, e.g. `option` or `command,option`

Hold Option while double-tapping Shift (`⌥⇧⇧`) and the script sees `TYPIST_MODIFIERS=option` -- one gesture that can mean two things, like "clean this up" versus "type it verbatim".

Variables with no value are absent rather than empty.

## Failure

A broken script never costs you a dictation. Typist types the raw transcript, shows a brief `Hook failed` notice, and logs the details when the script:

- exits nonzero
- prints nothing
- runs longer than 10 seconds (it's killed)
- fails to launch

## Example

```sh
#!/bin/sh
# Lowercase everything dictated into Slack, pass the rest through.
if [ "$TYPIST_APP" = "Slack" ]; then
  tr '[:upper:]' '[:lower:]'
else
  cat
fi
```
