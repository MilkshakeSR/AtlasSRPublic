# Atlas

**Your Mac's assistant: chat or talk with Claude or a free local model, in the same conversation.**

[![Download Atlas](https://img.shields.io/badge/Download-Atlas.dmg-0a84ff?style=for-the-badge&logo=apple)](https://github.com/MilkshakeSR/AtlasSRPublic/releases/latest/download/Atlas.dmg)

Atlas 2 brings Shade's voice assistant and Atlas's chat together in one app. If you used Shade, Atlas imports its chats, memories, voices and settings (Shade's own files are never changed).

| Chat | Welcome |
|---|---|
| ![A chat in Atlas with a reply from a local model](screenshots/chat.png) | ![The Atlas 2 welcome screen](screenshots/welcome.png) |
| **Voice settings** | **Your apps** |
| ![Voice settings: hotkey, end of speech, voices](screenshots/voice.png) | ![Integrations with your other Mac apps](screenshots/your-apps.png) |

## Features

- **Type or talk.** Hold ⌥Space to speak, release to send. Atlas can answer out loud with Apple, Kokoro, OpenAI or ElevenLabs voices.
- **Smart routing.** Simple questions go to a local model through [Ollama](https://ollama.com); harder ones go to Claude or Ollama Cloud, or choose **This Mac only (free)** so everything stays local.
- **Quick Ask** from anywhere with ⌥⇧Space.
- **Mac controls** when you ask: open apps, change settings, check why your Mac is slow. Anything that changes something asks first.
- **Works with your apps:** Lectern, Tradewind, Wanderfund, Pocket Pals, Driftscape and Resonance. Lectern 2.0 can pass a study chat on to Atlas, with the notes it used.
- **Memory** of what you tell it to remember, plus personas.
- **Dictation** into the message box at the cursor (⌘⇧D), with spoken punctuation. Hold the mic for a voice message.
- **Organised chats:** folders with colours and icons, select several chats at once, sort and filter, and **Recently Deleted** with Undo.
- **⌘K command palette**, slash commands (`/`) and @-mentions for a file, an app, the clipboard or another chat.
- **A hands-on tutorial** with a practice chat, plus a Feature Guide and a printable Cheat Sheet (Help menu).
- Markdown, code highlighting, attachments, follow-up suggestions, drafts, and export as PDF, Markdown or text.
- Ten languages, light and dark mode, VoiceOver and full keyboard support.

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 14 Sonoma or later
- Optional: [Ollama](https://ollama.com) for free local models, a Claude API key, or an Ollama key

## Install

1. [Download Atlas.dmg](https://github.com/MilkshakeSR/AtlasSRPublic/releases/latest/download/Atlas.dmg) and open it.
2. Drag **Atlas** to **Applications**.
3. The first time, right-click Atlas and choose **Open** (Atlas isn't notarized by Apple). If macOS still blocks it, go to **System Settings › Privacy & Security** and click **Open Anyway**.
4. Follow the short welcome tour. It explains each permission (microphone, speech recognition) before asking.

## Updates

Atlas checks for updates once a day and shows what's new before installing. You can check any time with **Atlas › Check for Updates…**, and change this in **Settings › Updates**.

## Privacy

Your chats, memories and settings stay on your Mac. Keys are kept in the Keychain. There's no analytics or tracking. A message only leaves your Mac when it goes to a cloud service you've set up (Claude, Ollama Cloud or a cloud voice); **Settings › Privacy** shows exactly what goes where, and **This Mac only** keeps everything local.

## Help

- [Report a problem](https://github.com/MilkshakeSR/AtlasSRPublic/issues/new) (or use **Help › Report a Problem…** in the app, which fills in your versions)
- [Version history](https://github.com/MilkshakeSR/AtlasSRPublic/releases)

© 2026. All rights reserved. See [LICENSE](LICENSE).
