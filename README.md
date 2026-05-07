# Final-Project
#  Science Wordle – Educational Vocabulary Game

##  Overview
Science Wordle is a Python-based educational game built using **Tkinter**.  
It helps students in grades 4–6 learn science vocabulary through an interactive word-guessing game.

Instead of memorizing definitions, students learn by playing and receiving instant feedback.

---

#Purpose
Traditional vocabulary learning methods can be repetitive and unengaging.  
This project turns learning into a game where students:
- Guess 5-letter science words
- Receive real-time feedback
- Learn definitions after each round

---

# Features

## Game Features
- Grade-level selection (4, 5, 6)
- 5-letter science word guessing
- 6 attempts per round
- Color-coded feedback system:
  - 🟩 Green = correct letter & position
  - 🟨 Yellow = correct letter, wrong position
  - 🟥 Red = incorrect letter

# Educational Features
- Built-in science vocabulary bank
- Word definitions shown after each round
- Optional AI-generated word support (if API is enabled)

---

#GUI Features
- Tkinter-based graphical interface
- Main game window
- Input box for guesses
- Submit and Play Again buttons
- Dynamic grid display for guesses
- Warning messages for invalid input
- Fixed window size (non-resizable)



# How the Game Works

1. User selects a grade level
2. A science word is loaded (from word bank or API)
3. Player enters guesses (5 letters each)
4. System provides feedback using colors
5. Player has 6 attempts to guess correctly
6. Game ends with win or loss message
7. Correct answer + definition is shown



# How to Run the Program

# Install required libraries:
`bash id="q8k3lm"
pip install tkinter
