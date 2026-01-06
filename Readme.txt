# 🎰 Slot Machine Simulator (Python)

A console-based slot machine game developed in Python.  
Players can deposit money, place bets on multiple lines, spin the machine, and earn winnings based on symbol combinations and probabilities.

This project is focused on practicing **Python fundamentals**, **game logic**, and **randomized systems** in a clean and structured way.

---

## 🎮 How the Game Works

1. The player deposits an initial balance.
2. The player selects how many lines to bet on (1–3).
3. The player chooses a bet amount per line.
4. The slot machine spins randomly.
5. Symbols are displayed in a 3x3 grid.
6. Winnings are calculated based on matching symbols across selected lines.
7. The balance updates after each spin.
8. The player can continue playing or quit at any time.

---

## 🧠 Concepts Practiced

- Functions and modular programming
- Loops and conditionals
- Dictionaries and lists
- Input validation
- Random number generation
- Probability-based logic
- Console-based application flow
- Basic financial calculations

---

## 📦 Requirements

- Python 3.x  
- No external libraries required (only Python standard library)

---

## ▶️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/slot-machine-simulator.git
Navigate to the project directory:

bash
Copy code
cd slot-machine-simulator
Run the game:

bash
Copy code
python slot_machine.py
⚙️ Game Rules
Maximum number of lines: 3

Minimum bet per line: $1

Maximum bet per line: $100

Each symbol has a different frequency and payout value:

Symbol	Frequency	Payout Value
A	Low	High
B	Medium	Medium
C	High	Low
D	Very High	Lowest

A winning line occurs when all symbols in the same row match.

🖥️ Example Gameplay
text
Copy code
What would you like to deposit? $ 100
Current balance is $100
Enter the number of lines to bet on (1-3): 2
What would you like to bet on each line? $ 10
You are betting $10 on 2 lines. Total bet is equal to: $20

A | B | C
A | B | C
A | B | C

You won $100.
You won on lines: 1 2
🚀 Possible Improvements
Add a graphical interface (GUI)

Allow the player to choose symbols

Add sound effects

Implement a betting history

Add difficulty levels

Improve payout balancing

Write automated tests

📚 Educational Purpose
This project was created for educational purposes to strengthen understanding of Python programming, especially:

Control flow

Data structures

Randomized algorithms

Console-based user interaction

It is suitable for beginners and early-intermediate Python developers.

🧑‍💻 Author
Luis Fernando Agamez
Software engineer/
Software Developer/ Full Stack Developer 