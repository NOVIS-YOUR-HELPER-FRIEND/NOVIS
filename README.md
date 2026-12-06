# NOVIS

**A voice-first desktop assistant for Windows.** Talk to him, show him things on
your webcam, let him research, coach, build and keep an eye on your PC — in a
dark, holographic interface built around a living particle orb.

> Windows 10/11 (64-bit) · free download · bring your own AI key (a free Gemini key works)

---

## Download

1. Go to **[Releases](../../releases/latest)** and download **`NOVIS-windows.zip`**.
2. Right-click the zip → **Extract All…** (don't run it from inside the zip).
3. Open the extracted `NOVIS` folder and run **`NOVIS.exe`**.

**"Windows protected your PC"?** NOVIS isn't code-signed yet, so SmartScreen
warns about any new app. Click **More info → Run anyway**. Some antivirus tools
are also wary of new, unsigned Python-built apps; if yours quarantines it,
restore it and allow `NOVIS.exe`.

The first start takes a little longer: NOVIS downloads his speech model
(a few hundred MB) once, then works offline for listening.

## First run

A short setup tour walks you through:

- **Your AI** — paste a key from Google Gemini (free), Anthropic Claude, OpenAI,
  Groq or OpenRouter. The tour checks it works before you continue.
- **Privacy** — what may be sent to your AI provider and what never leaves your PC.
- **His voice** — Windows voices out of the box, or a Fish Audio voice if you have a key.
- **How to use him** — the dock, voice commands and keyboard shortcuts.

## What he can do

| | |
|---|---|
| **Talk** | Just speak ("Novis, …") or start typing anywhere. He answers out loud with live captions. |
| **Vision Mode** | "Open cam" — ask "what am I holding?", "do you like my fit?", "is my desk tidy?", or "focus on that". |
| **Research** | "Research …" / "search about …" — a cited answer plus the real pages as tabs in his built-in browser. |
| **World Desk** | "Check the news today", "how's gold doing?", "what's going on around the world?" — markets, calendar, news videos. |
| **Study helper** | "Help me with this problem" — he explains what's on your screen and draws on it. |
| **Chess coach** | "What move should I play here?" on analysis, puzzles, lessons or vs the computer. *He never helps mid-game against a person (fair play).* |
| **Developer Mode** | "Make me a snake game" — he writes it, you review, nothing is saved until you approve. |
| **Hand Orb & Hand Control** | Play with his orb using your hands, or steer the mouse with your palm. |
| **Bedtime watch** | "Watch me tonight" — asleep with nothing downloading? He turns the PC off (silent 60 s countdown first). |
| **Music, piano, reminders, apps** | "Play …", "open the piano", "remind me at 6 to …", "open Discord". |
| **Computer stats** | "Display my computer stats" pins CPU/GPU/RAM to his home screen. |

Press the **ⓘ** button in the dock for the full list, with example phrases.

**Shortcuts:** `F11` full screen · `Esc` back · start typing to open the type bar.

## Privacy

- Everything he stores — settings, memories, playlists — stays on your PC in
  `%LOCALAPPDATA%\Jarvis Release`. Your API keys are encrypted with Windows' own protection.
- The camera and microphone are only used for the features you turn on. Camera
  pictures are only sent to your AI provider when you ask a question about them,
  and only if you allowed it in the setup tour.
- The bedtime watch and hand control run entirely on your PC — nothing is recorded or sent.
- There is no account, no tracking and no telemetry.

## Requirements

- Windows 10 or 11, 64-bit, ~1.2 GB free disk
- A microphone (a headset works best — on speakers, start with his name to interrupt him)
- An internet connection and an AI key for conversation (Gemini's free tier is enough)
- Optional: a webcam for Vision Mode, Hand Orb, hand control and the bedtime watch

## Uninstall

Delete the `NOVIS` folder. To also remove his memories and settings, delete
`%LOCALAPPDATA%\Jarvis Release`.

---

NOVIS is free to use. The source code is not published.
