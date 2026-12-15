<p align="center">
  <img src="media/icon.png" width="96" alt="Uxie icon">
</p>

<h1 align="center">Uxie</h1>

<p align="center"><i>where intelligence meets imagination</i></p>

<p align="center">
  <img src="media/uxie-character.png" width="260" alt="Uxie, a small glossy white robot with violet eyes">
</p>

Uxie is my own Jarvis. It's a personal AI assistant that lives on my Windows laptop and runs **fully offline**: the brain, the voice and the ears all run on my own machine. Nothing goes to the cloud.

I press a hotkey and it appears. I talk to it or type, it does things on my PC, and when I close it, it closes completely. Nothing stays running in the background, so my games get the whole GPU.

> **This is a showcase repo.** The source code is private. Here you'll find what Uxie is, what it can do and how it's built.

![Uxie's glass HUD with the robot in the middle, now playing, battery, news and PC health cards](media/screenshot-hud.jpg)

## What it can do

- **Talk and listen.** Speak to it with the laptop mic and it answers out loud with a custom voice.
- **Control the PC.** Volume, brightness, apps, power, media, a game mode, PC health.
- **Find things.** Search files, ask questions about my documents, explain an error I just copied.
- **Daily stuff.** Reminders, calendar, focus timer, study buddy, quick notes, weather, a news slideshow when online.
- **Phone link.** Messages and calls through Windows Phone Link, phone music control, a battery card for my phone and earbuds.
- **Media tools.** Video to GIF, audio extractor, trimmer, voice and screen recorder, Morse code.
- **Fun.** Mini games (tic-tac-toe, trivia, riddles), skins, it dances when music plays, and celebrates with a party hat.
- **Works with my other apps.** It can open and add to [Aion](https://github.com/Manoj-lab777/aion), control my [desktop pet](https://github.com/Manoj-lab777/desktop-pet) and has its own [dynamic island](https://github.com/Manoj-lab777/uxie-island).

## How it's built

| Part | What I used |
|---|---|
| Brain | A local LLM (Qwen 3.5 9B) through Ollama, with tool calling, kept fully in GPU memory |
| Voice | Kokoro text-to-speech, my own blend of two voices |
| Ears | Local speech recognition |
| App | Python 3.12 + pywebview, glass HUD in HTML/CSS |
| Character | A 3D robot made with three.js, with expressions, hands and skins |

**Hotkeys:** open, hide/show, close fully, and "explain the error I just copied".

## Status

Working on my laptop since October 2026, and I keep adding features to it.

## Copyright

Copyright (c) 2026 Manoj ([@Manoj-lab777](https://github.com/Manoj-lab777)). All rights reserved. See [COPYRIGHT.md](COPYRIGHT.md).
