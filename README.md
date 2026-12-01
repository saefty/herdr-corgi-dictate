# Corgi · Dictate for Herdr

<p align="center"><img src="docs/screenshots/hero.webp" width="100%" alt="Corgi Dictate: a Herdr window with the float Recording 0:12, Stop and ✕ at the bottom, in front of a window with the notice Dictation isn't set up and the install commands" /></p>

<p align="center"><sub>✓&nbsp;Free,&nbsp;MIT &nbsp;·&nbsp; ✓&nbsp;Runs&nbsp;locally &nbsp;·&nbsp; ✓&nbsp;herdr-app&nbsp;0.1.14+</sub></p>

Part of [Corgi](https://github.com/saefty/herdr-corgi), a set of Herdr mods that plug into each other.

Speak instead of typing, in any terminal in Herdr. Press ⌘⇧M, talk, press ⌘⇧M again: the text is transcribed on
your Mac and pasted where your cursor is, without pressing Enter. You read it, fix a word, and send it yourself.

macOS only. Nothing leaves the machine: ffmpeg records, [parakeet-mlx](https://github.com/senstella/parakeet-mlx)
transcribes on Apple Silicon, and the model detects the language by itself.

The screenshots on this page show the app in a test window with invented data. The microphone stays off there: a
stand-in answers for the recorder, so each screenshot shows the state a command leads to, without a real dictation.

## What it does

### Dictate into the focused terminal

**Can I talk to my agent instead of typing?** Press ⌘⇧M and speak. A small float at the bottom counts the time;
press ⌘⇧M again or Stop.

![A Herdr window with a shell in ~/code/bookshelf and, at the bottom of the terminal, the float: a red dot, Recording 0:12, Stop and ✕](docs/screenshots/recording.webp)

- After you stop, the float shows "Transcribing…" and the text is pasted into the focused terminal as one line,
  never with Enter. Your previous clipboard text is put back.
- ✕ cancels: nothing is typed.
- A worker loads the model while you speak, so only the transcription itself is left after you stop.

### Missing ffmpeg or parakeet-mlx

If a program is missing, the key shows what to install.

![A Herdr window with the notice Dictation isn't set up: Dictation needs: brew install ffmpeg · uv tool install parakeet-mlx](docs/screenshots/setup.webp)

- The hint names only what is missing, with the command to install it. The chat bar's mic tooltip says the same.
- The mod never installs anything itself.
- Nothing keeps running: recording stops at `maxSeconds`, and the worker exits after one transcription.

## Details

### Use cases

- **A long prompt for an agent.** Explain the bug the way you would to a colleague; the words land in Claude Code's
  input, ready to edit. Nothing is submitted until you press Enter.
- **Answering an agent from the chat bar.** With the [chat bar](https://github.com/saefty/herdr-corgi-chatbar) installed,
  each reply field has a mic: click it, speak, and click it again. The text is appended to that bubble's field.
- **A shell command you can say faster than type.** It lands on the prompt line; you check it before running it.
- **Your own mod.** It can ask for a recording and get the text back instead of having it typed.

### Features

- One key to start and stop (`dictate.toggle`, ⌘⇧M in the sample `keys.json`). While recording a small float at the
  bottom shows a pulsing dot and the time, with Stop and ✕ (cancel, nothing typed). Then "Transcribing…", then it
  disappears.
- A quiet hint for the first 4 weeks: now and then, when the agent you are looking at stops and waits, a dim
  "🎙 ⌘⇧M to dictate" chip shows for 5 s (at most twice a day, 2 h apart). Click it to start, × to hide it for good;
  it also stops after your third dictation.
- Fast after you stop: a worker loads the model while you speak and warms it up on a second of silence, so only the
  transcription itself is left.
- Pastes into the terminal that has focus when the text is ready, as a paste (bracketed), never with Enter. Line
  breaks are removed. With no terminal focused, the text stays on the clipboard and a toast says so. Your previous
  clipboard text is put back after the paste.
- Nothing stays running: the worker exits after one transcription (or after a timeout), recording stops at
  `maxSeconds`, and cancel or closing Herdr stops both.
- Missing ffmpeg or parakeet-mlx: a toast (and the chat bar's mic tooltip) says what to install. It never installs
  anything itself.

## Requirements

| What | Needed for | Install |
|---|---|---|
| macOS on Apple Silicon | everything | |
| Herdr | everything | |
| `python3` | the recorder and worker scripts (standard library only) | ships with the Xcode command line tools |
| ffmpeg | recording (avfoundation) | `brew install ffmpeg` |
| parakeet-mlx | transcription | `uv tool install parakeet-mlx` |

Herdr needs microphone access the first time (System Settings → Privacy & Security → Microphone).

## Install in three steps

<table>
<tr>
<td align="center" valign="top" width="33%"><h3>1</h3><b>Add the mod</b><br /><sub>With <a href="https://github.com/saefty/herdr-corgi">Corgi</a>: <code>corgi enable dictate</code>. By hand: copy <code>mods/dictate</code> to <code>~/.config/herdr-app/mods/</code>.</sub></td>
<td align="center" valign="top" width="33%"><h3>2</h3><b>Add the key and the float</b><br /><sub>Corgi asks before it adds ⌘⇧M. By hand: merge <code>keys.json</code> into <code>~/.config/herdr-app/keys.json</code>. Either way, add the floating block below to your layouts.</sub></td>
<td align="center" valign="top" width="33%"><h3>3</h3><b>Check it</b><br /><sub>Corgi does this for you. By hand: <code>herdr-app check ~/.config/herdr-app/mods/dictate</code>. Then press ⌘⇧M and speak.</sub></td>
</tr>
</table>

Or tell your agent: `Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/saefty/herdr-corgi-dictate/tree/main`

By hand, step by step:

1. Copy `mods/dictate` to `~/.config/herdr-app/mods/`.
2. Add a floating block to each layout you use (`~/.config/herdr-app/layouts/<name>.json`), on the root node or the
   node that holds your terminals. The key reaches dictate only in layouts that have it:

   ```json
   "floating": [
     { "id": "dictate", "content": { "mod": "dictate" }, "edge": "bottom", "align": "center" }
   ]
   ```

3. Merge `keys.json` into `~/.config/herdr-app/keys.json` (`"cmd-shift-m": "dictate.toggle"` under `global`), or
   pick another free key.
4. Optional: `~/.config/herdr-app/dictate.config.json`:

   ```json
   { "model": "mlx-community/parakeet-tdt-0.6b-v3", "device": "0", "maxSeconds": 300 }
   ```

   `model` is any parakeet-mlx model on Hugging Face (default as above; the first use downloads it), `device` the
   avfoundation audio input (`ffmpeg -f avfoundation -list_devices true -i ""` lists them), `maxSeconds` the
   longest recording.
5. Run `herdr-app check ~/.config/herdr-app/mods/dictate`.

It runs `python3 mods/dictate/voice.py`, which starts ffmpeg and parakeet-mlx's own python, and writes the recording
and the transcript to a folder in your temp directory (deleted after use). It reads the clipboard and runs Herdr's
`terminal.paste`. It makes no network calls, except parakeet-mlx downloading a model it doesn't have yet.

## Customize

Without touching code:

- **Model, microphone and longest recording:** `model`, `device` and `maxSeconds` in `dictate.config.json`
  (step 4 above).
- **The key:** ⌘⇧M comes from `keys.json`. Bind `dictate.toggle` to any free key instead.
- **Where the float shows:** `edge` and `align` in the floating block, and only in the layouts you add it to.
- **A mic in the chat bar's reply fields:** install the [chat bar](https://github.com/saefty/herdr-corgi-chatbar).

If you change the code itself, your edits survive `corgi update`: Corgi merges your version with the old and the
new release. `corgi diff dictate` shows what you changed, and `corgi resolve dictate` helps when an update and your edit
touch the same lines.

## Tests

`node --test mods/dictate/test_route.mjs`, and one real transcription without the mic:

```sh
say -o /tmp/hello.aiff "Hello world" && ffmpeg -y -i /tmp/hello.aiff -ac 1 -ar 16000 /tmp/hello.wav
python3 mods/dictate/voice.py transcribe /tmp/hello.wav ~/.config/herdr-app/dictate.config.json
```

## For mod authors

How to ask for a recording from your own mod and get the text back: [PROVIDERS.md](mods/dictate/PROVIDERS.md).

## License

MIT
