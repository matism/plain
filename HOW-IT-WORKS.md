# How Plain works, and how it keeps you safe

Plain should be easy to trust. Here is what it does, what it doesn't, and how you can check.

## The parts

- **Plain** is the app you see: the window, your chats, the models, and the guard rails below.
- **llama.cpp** runs the model on your Mac and writes the answers. It only computes text.
- **The model** (for example Qwen or Gemma) is a file made by others and downloaded from Hugging Face. Plain doesn't make or change models.
- **The agent** (pi or Hermes), only in *Agent* mode: it gives the model tools, like reading and writing files or running commands, and carries them out.

In *Chat* mode there is no agent: your message goes straight to llama.cpp, and the answer comes back. Nothing on your Mac is changed.

## What stays on your Mac

Everything you type, every answer and every file. Plain has no accounts, no analytics and no tracking, and never sends your chats anywhere.

Plain only goes online for these:

| What | Where |
|---|---|
| Finding and downloading models, and their makers' logos | huggingface.co |
| Checking for Plain updates, once a day | github.com |
| Setting up an agent, once (Node.js, pi, Hermes) | nodejs.org, registry.npmjs.org, Hermes' installer |
| Websites an agent wants to reach, only after you allow each one | the site itself |

*Offline mode* (in the sidebar) blocks all of it. Models you already have keep working.

## Agents work in a sandbox

Plain starts each agent inside macOS's own sandbox (`sandbox-exec`), with rules made for that one chat. macOS itself enforces them, not the agent, and every command the agent starts runs under the same rules.

- **Writing** is only possible in the chat's work folder, folders you allowed for that chat, and the agent's own scratch folder.
- **Reading** is possible in system folders (so tools like `git` and `python` work) and the chat's folders, but not in the rest of your home folder: not your documents, photos, mail or other chats.
- **Also blocked:** opening other apps, controlling apps (AppleScript), your clipboard, your passwords (Keychain) and apps' settings.
- **Another folder** needs your OK, per chat. You see and can remove access in the folder menu below the message field and in Settings.
- When folders change, Plain restarts the agent with the new rules (the sandbox can't change while it runs). The conversation continues.

llama.cpp runs in a sandbox of its own: it can't write anything except temporary files and has no internet at all.

## Websites need your OK

The sandbox doesn't let agents onto the internet themselves. They can't even look up a web address. Their only way out is Plain's own gatekeeper, which:

- asks you for every new site (*Allow*, *Always Allow* or *Deny*), in the chat that asked,
- never lets an agent reach services on your own Mac, and your home network (router, NAS) only if you allow exactly that,
- checks the address once and connects exactly there, so a site can't redirect the agent somewhere else afterwards.

## What it can't protect you from

- **What you allow.** In its work folder, an agent can change and delete files. Keep backups of anything important.
- **Sites you allow.** An agent could send what's in its work folder there.
- **Turning it off.** In Settings you can switch off the sandbox or allow all sites. Then these limits no longer apply.
- **The model.** Answers can be wrong. Check what matters.

## Nothing keeps running

Closing the window quits Plain, and quitting stops everything Plain started: the engine, the agents and the commands they ran. If something is still running when you quit, Plain asks.

## Check it yourself

- **The sandbox:** in *Agent* mode, ask the agent to create a file on your Desktop (outside its work folder). It can't: macOS answers "Operation not permitted". Then ask it to read a file in your Documents folder: the same.
- **The network:** a network monitor (for example Little Snitch or LuLu) shows that Plain only connects to the places in the table above, and agents only to Plain itself.
- **The tests:** every release is tested with real agents in the sandbox. They try to reach your Mac's own services, the internet without asking, other chats and folders without permission. All of it must fail.

See also the [Terms of Use](TERMS.md).
