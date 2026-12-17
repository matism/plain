<p align="center">
  <img src=".github/readme/icon.png" width="128" alt="Plain icon">
</p>

<h1 align="center">Plain</h1>

<p align="center">
  AI models on your Mac, made simple.<br>
  <b>Chat, or let an agent work in a folder. Private, offline, free.</b>
</p>

<p align="center">
  <a href="https://github.com/matism/plain/releases/latest/download/Plain.dmg"><img src=".github/readme/download.svg" width="300" alt="Download Plain for macOS"></a>
</p>

<p align="center">
  <sub>Opens <code>Plain.dmg</code>: drag Plain into Applications and open it.<br>
  Plain then downloads an AI model for your Mac (2 to 20 GB, once), so plan a few minutes.</sub>
</p>

<p align="center">
  <img src=".github/readme/screenshots/chat.png" width="90%" alt="A chat in Plain">
</p>

---

## Why Plain

I wanted to use the AI models that run on my own Mac. The apps for that felt like cockpits:
servers, ports, sliders, model formats, and no clear idea what was still running in the
background after I closed them.

Plain is the opposite:

- **Pick a model, start talking.** Plain suggests one that fits your Mac and downloads it.
- **Nothing keeps running.** Close the window and Plain quits, together with everything it started.
- **Nothing leaves your Mac** unless you say so. No account, no cloud, no tracking.
  [How Plain makes sure of that](HOW-IT-WORKS.md).
- **Numbers stay out of the way.** Tokens, speed and memory are one click away, not on screen.

## Start in three steps

1. **Open Plain.** It checks what your Mac can do. (Help → *Welcome to Plain* brings this
   back any time.)
2. **Choose a model.** One that runs well on your Mac is preselected. Models you already have from
   other apps show up too.
3. **Choose what it should do:** *Chat* for questions, writing and ideas, or *Agent* to let it work
   with files in a folder.

<p align="center">
  <img src=".github/readme/screenshots/welcome.png" width="32%" alt="Welcome to Plain">
  <img src=".github/readme/screenshots/welcome-model.png" width="32%" alt="Choosing a model">
  <img src=".github/readme/screenshots/welcome-mode.png" width="32%" alt="Choosing Chat or Agent">
</p>

## Chat

Ask, write, think out loud. Drop in text files, PDFs or images (with a model that can see).
Up to three chats can answer at the same time.

## Agent

The agent works in a folder you choose: it reads and changes files, runs commands and searches the
web. Under the hood it uses [pi](https://www.npmjs.com/package/@earendil-works/pi-coding-agent) or
[Hermes](https://hermes-agent.nousresearch.com), which Plain installs for you when you pick *Agent*.

It works in a sandbox and asks before anything leaves its folder:

- **Files:** it can only change its work folder. Other folders need your OK, per chat, and you can
  take that back any time.
- **Internet:** every website needs your OK (*Allow*, *Always Allow*, *Deny*). *Offline mode*
  blocks everything with one switch.
- **Your Mac:** no access to other apps, your keychain, your clipboard, or services on your Mac and
  local network.
- **Background commands** an agent started stop when you quit. Plain asks first.

How the sandbox works, what goes online and what never does: [How Plain works](HOW-IT-WORKS.md).

<p align="center">
  <img src=".github/readme/screenshots/agent.png" width="90%" alt="An agent asking to reach a website">
</p>

## Models

Plain shows which models run well on your Mac and downloads them for you, from Hugging Face. Filter
by how well they fit, size, use or maker, sort by what's trending or most downloaded, or paste a link
to a model you found on huggingface.co. Models you already have from other apps show up too.

<p align="center">
  <img src=".github/readme/screenshots/models.png" width="90%" alt="Choosing a model in Plain">
</p>

## Requirements

- A Mac with Apple silicon (M1 or later), macOS 14 or later
- 16 GB of memory for the agent; 8 GB is enough to chat with a smaller model
- Room for the model you pick, usually 5–20 GB

## What Plain downloads

Only what you ask for:

- **Models** from [Hugging Face](https://huggingface.co), when you pick one.
- **Agent tools**, only when you choose *Agent*: pi and, if your Mac doesn't have it,
  [Node.js](https://nodejs.org). Hermes only if you pick it.

Your chats stay on your Mac, in `~/Library/Application Support/Plain`.

Plain checks for updates once a day (via [Sparkle](https://sparkle-project.org)), never while
*Offline mode* is on. You can turn this off in Settings.

## Uninstall

1. Quit Plain.
2. Move Plain from Applications to the Trash.
3. Optional: delete `~/Library/Application Support/Plain` (chats, downloaded models, agent tools)
   and the work folder `~/Plain`, if you don't need what's in it.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/matism/plain/issues).

The source code is not public; this repository hosts the releases.

## Credits

Plain runs models with [llama.cpp](https://github.com/ggml-org/llama.cpp), included in the app
under the MIT License ([llama.cpp-LICENSE.txt](llama.cpp-LICENSE.txt)). pi, Hermes and Node.js
come from their own sources, under their own licenses.

Designed by Mathias Placho, built together with [Claude](https://claude.ai).

---

<p align="center">
  Sponsored by <a href="https://www.userbrain.com/en/">Userbrain</a><br>
  Made with ♥ by <a href="https://www.linkedin.com/in/mathiasplacho">Mathias Placho</a>
</p>
