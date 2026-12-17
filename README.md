<p align="center">
  <img src="icon.png" width="128" alt="REQ icon">
</p>

# REQ

Dictation and writing for Mac. Hold a key, talk, and the text is typed where your cursor is.

<p align="center">
  <a href="https://github.com/zeffou/REQ/releases/latest/download/REQ.dmg"><b>⬇ Download REQ for Mac</b></a><br>
  <a href="https://getreq.pages.dev/">Website</a>
</p>

## Install

1. [Download REQ.dmg](https://github.com/zeffou/REQ/releases/latest/download/REQ.dmg)
   and open it.
2. Drag **REQ** into your Applications folder.
3. Open REQ. macOS asks you to confirm, because the app came from the internet.
4. Allow **Microphone** and **Accessibility** when asked. REQ needs them to hear you
   and to type the text for you.

REQ is signed and notarized by Apple.

## Features

- **Dictation:** hold `fn`, right `⌥` or right `⌘`, talk and let go, in any app
- **Transcriptions:** a searchable list of what you said, with copy and delete
- **Dictionary:** your own words, names and corrections
- **Read aloud:** select text and press `⌘D`, in English or Swedish
- **Rewrite:** five styles plus your own, in English or Swedish
- **Chat:** a small chat, with a second provider that steps in if the first one fails
- **Looks:** light or dark, with glass in dark mode

## API keys

Dictation with Apple's on-device engine and read aloud work without a key. For the rest
you add your own in **Settings → API Keys**.

| Key | Used for |
|---|---|
| Groq | Whisper dictation, chat, rewrites |
| Google Gemini, OpenAI, Anthropic, Mistral | Chat, images, rewrites |

## Requirements

- A Mac with Apple silicon, running macOS 26 or later

## Privacy

REQ has no analytics or telemetry. Your keys are stored in the macOS Keychain and sent only
to the provider they belong to. What you say, write or rewrite leaves your Mac only when you
use one of those providers.

## License

© 2026 zeffou. All rights reserved. REQ is free to download and use; the source code is not
published.
