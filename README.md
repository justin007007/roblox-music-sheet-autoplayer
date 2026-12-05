# 🎹 Roblox Piano Studio

A sleek, always-on-top Python desktop GUI that converts Virtual Piano text sheets into real-time keyboard inputs for Roblox piano games.

## ✨ Features
* **Global `F6` Hotkey:** Start or emergency-stop playback anytime while focused inside Roblox using Windows' native hotkey API (`RegisterHotKey`).
* **Full Virtual Piano Notation Support:** Plays single notes, uppercase/shifted black keys (`! @ $ % ^ * (`), simultaneous chords (`[tyu]`), and rhythmic pauses (`|` and spaces).
* **Live Tempo Slider:** Adjust the delay between notes (`0.03s` – `0.35s`) in real time while a song is playing.
* **Built-In Full Song Presets:** Preloaded with full arrangements including *Golden Hour*, *Metamorphosis*, *Interstellar*, *Rush E*, *Giorno's Theme*, *Megalovania*, *Experience*, and *Moonlight Sonata*.
* **Custom Preset Saver (`+ Save Song`):** Save your own pasted sheets and custom speeds permanently into `custom_presets.json`.
* **Loop Mode & Progress Bar:** Toggle continuous looping on the fly and track song completion visually.

## 🚀 Setup & Installation

### 1. Requirements
* Windows OS (for the global `F6` hotkey)
* Python 3.8+

### 2. Install Dependencies
```bash
pip install pynput
```

### 2. Unzip files
unzip and make sure it is like
 music player(main folder)
         
         player.py
         
         presets.py
        
         _pycache_
         
### 4. Run the App
Keep `player.py` and `presets.py` in the same folder, then run:
```bash
python player.py
```
or
```bash
python player.pyw
```
for no terrminal

*(Tip: If Roblox runs with elevated privileges on your system, run your terminal as Administrator so keystrokes register in-game.)*

DO NOT CLOSE THE TERMINAL(Will $\color{red}{\text{!!!CLOSE!!!}}$ app)

## 🎮 How to Use
1. Launch **Roblox Piano Studio** and sit at an in-game piano in Roblox.
2. Select a song from the **Preset Dropdown** or paste any Virtual Piano music sheet into the text box.
3. Adjust the **Delay** slider to match the song's tempo (standard speed is `0.11s` – `0.15s`).
4. Click into Roblox and press **`F6`** to start playing—press **`F6`** again at any time to stop.

## ⚠️ Disclaimer
This tool is intended for educational and personal entertainment purposes. Always check the rules of the specific Roblox experience before using automated input tools.
