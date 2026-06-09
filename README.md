# 🎮 Simon Says Memory Game — Arduino Nano

A hardware-based Simon Says memory game built on **Arduino Nano**, featuring LED sequences, button input, buzzer feedback, and a **Super Mario theme** reward every 5 correct rounds.

---

## 📌 Project Overview

The player must memorize and repeat a randomly generated LED sequence that grows longer each round. One wrong move or timeout → **Game Over**. Complete all 20 rounds → **You Win!**

---

## 🔧 Hardware Components

| Component     | Quantity | Pin(s)     |
|---------------|----------|------------|
| Arduino Nano  | 1        | —          |
| Push Buttons  | 3        | 4, 5, 6    |
| LEDs          | 3        | 8, 9, 10   |
| Buzzer        | 1        | 3          |
| Resistors     | —        | As needed  |

---

## 🎯 How to Play

1. Power on the Arduino
2. **Hold all 3 buttons simultaneously** to start the game
3. Watch the LED sequence carefully
4. Repeat the sequence by pressing the correct buttons in order
5. Each round adds one more step to the sequence
6. **Every 5 correct rounds** → 🎵 Super Mario theme plays as a reward!
7. Complete 20 rounds to **WIN**

---

## 🧠 Game Logic

- Random sequence generation using `analogRead(A0)` as a true random seed
- 5-second timeout per button press — no response = Game Over
- Score progression up to 20 rounds maximum
- Modular functions: `runGame()`, `showSequence()`, `waitButton()`, `gameOver()`, `winAnimation()`

---

## 🔊 Sound & Visual Feedback

| Event              | LED Behavior            | Buzzer           |
|--------------------|-------------------------|------------------|
| Game Start         | Sequential intro flash  | —                |
| Sequence Display   | Each LED lights up      | Unique tone/LED  |
| Correct Answer     | —                       | 2-tone success   |
| Every 5 Rounds     | Celebratory blink       | 🎵 Mario Theme   |
| Game Over          | All LEDs flash          | Descending tones |
| Win                | Chase animation         | 🎵 Mario Theme   |

---

## 💻 Software & Simulation

- **Language:** C/C++ (Arduino)
- **IDE:** Arduino IDE
- **Simulation:** [WokWi](https://wokwi.com) — tested and validated before hardware build

---

## 📁 Repository Structure

```
simon-says-arduino/
├── simon_says.ino       # Main source code
└── README.md            # Project documentation
```

---

## 🛠️ Skills Applied

`Arduino` · `C/C++` · `Embedded Systems` · `Digital I/O Interfacing` · `Modular Programming` · `Hardware Prototyping` · `Circuit Simulation (WokWi)`

---

## 👨‍💻 Author

**Mario Halim Harby Bostan**
Electronics & Communications Engineering Student — October 6 University
[LinkedIn](https://www.linkedin.com/in/) · [Email](mailto:mariohalim05@gmail.com)
