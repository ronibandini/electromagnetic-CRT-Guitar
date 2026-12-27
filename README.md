# 📺 Electromagnetic CRT Guitar

**An experimental electronic instrument that turns a CRT television into an electromagnetic sound source.**

Built with an Arduino Nano, analog sliders, potentiometers, a modified CRT television and an external inductive coil. The instrument uses electromagnetic induction to capture sound from the television and route it to a guitar amplifier.

---

## 🎛️ Hardware & Controls

| Component | Function |
|---|---|
| Arduino Nano | Generates musical frequencies |
| CRT television | Electromagnetic sound source |
| 2 linear sliders | Select notes across two frequency ranges |
| Scale potentiometer | Switches between A minor pentatonic and chromatic modes |
| Octave potentiometer | Changes the selected octave |
| 3D-printed bending lever | Continuously raises pitch up to approximately two semitones |
| Inductive coil | Captures electromagnetic variations near the CRT |
| Guitar amplifier | Amplifies the captured signal |

**A minor pentatonic:** A, C, D, E, G, with Eb as the blues passing note.

---

## ⚡ How It Works

The instrument uses the CRT's electromagnetic emissions to produce an audible guitar signal.

1. 🎚️ The sliders and potentiometers determine the selected musical frequency.
2. 🧠 The Arduino Nano generates the corresponding tone.
3. 📺 The signal is sent to the CRT's composite video RCA input.
4. 🧲 The CRT produces changing electromagnetic fields.
5. 🎸 An external inductive coil captures these variations through electromagnetic induction.
6. 🔊 The coil's electrical output is connected to a guitar amplifier.

The coil operates as an external inductive pickup, with no electrical connection to the television.

---

## 💾 Firmware Installation

The firmware is distributed as a compiled `.hex` file for the **Arduino Nano**.

The easiest way to install it is using the [Arduino Web Flasher](https://arduino-web-flasher.onrender.com/).

**Installation steps:**

1. Open the [Arduino Web Flasher](https://arduino-web-flasher.onrender.com/).
2. Select the firmware `.hex` file.
3. Choose **Arduino Nano** as the board.
4. Click **Upload to Arduino**.
5. Select the Arduino's USB serial port when prompted.
6. Wait for the upload process to finish.

<details>
<summary>ℹ️ Requirements</summary>

- Arduino Nano
- USB data cable
- Chrome or another Web Serial-compatible browser
- Compiled `.hex` firmware file

</details>

---

**Electromagnetic CRT Guitar**  
An experimental instrument by **Roni Bandini**.
