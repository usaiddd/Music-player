# 🎵 Music Player
### A Terminal-Based Offline Music Player in C++

> Play your local music directly from the terminal — no GUI, no internet, just your songs and the command line.

---

## What is this?

A lightweight, **offline music player** that runs entirely in the terminal. Built in C++ and powered by the **BASS audio library**, it lets you load and play local audio files without any graphical interface. Everything is controlled through the keyboard, straight from your terminal.

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | C++ |
| Audio Engine | BASS (`bass.dll`) |
| Platform | Windows |

---

## Project Structure

```
Music-player/
├── main.cpp              # Entry point — core player logic
├── Header_Files/         # C++ header files (.h) for the project
├── Info_files/           # Song metadata and track info
├── audioloc/             # Stores file paths to your local audio files
├── buffer.txt            # Temporary buffer for active playback state
├── bass.dll              # BASS audio library (required for sound output)
└── .gitignore
```

---

## How It Works

1. **Audio paths** are stored in the `audioloc/` folder — the player reads from here to know which songs are available.
2. **BASS library** handles all actual audio decoding and playback under the hood.
3. **`buffer.txt`** keeps track of the current playback state between operations.
4. **`Info_files/`** stores song metadata that gets displayed in the terminal during playback.
5. You control everything — play, skip, stop — directly through the terminal.

---

## Setup & Installation

### Prerequisites
- Windows OS
- A C++ compiler (g++ / MinGW or MSVC)
- The `bass.dll` file (already included in the repo)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/usaiddd/Music-player.git
cd Music-player

# 2. Compile the project
g++ main.cpp -o MusicPlayer -L. -lbass

# 3. Add your audio file paths to the audioloc/ folder

# 4. Run the player
./MusicPlayer
```

> ⚠️ Make sure `bass.dll` is in the **same directory** as your compiled executable, or the audio engine won't initialize.

---

## Adding Your Music

Place your audio file paths inside the `audioloc/` directory. The player reads these paths to build your playlist. Supported formats depend on the BASS library, which includes **MP3, WAV, OGG, FLAC**, and more.

---

## Key Concepts

**BASS Library** — A powerful C/C++ audio engine by [Un4seen](https://www.un4seen.com/). It handles loading, streaming, and playback of audio files via a single `.dll`.

**`audioloc/`** — Acts as the player's song source. Point it to wherever your music lives on your machine.

**`buffer.txt`** — Lightweight state file that tracks what's currently playing, so the player can resume or update its display correctly.

---

## Limitations

- Windows only (due to `bass.dll`)
- No graphical interface — fully terminal-based
- Music paths must be added manually to `audioloc/`

---

## Author

**usaiddd** — [github.com/usaiddd](https://github.com/usaiddd)
