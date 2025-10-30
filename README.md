🎮 Tic Tac Toe (Console Game in C#)

A simple console-based Tic Tac Toe game written in C#.
Two players take turns marking the spaces in a 3×3 grid with X and O until one wins or the game ends in a tie.
---------------------------------------------------
🧩 Features

Two-player gameplay (Player 1 ➜ X, Player 2 ➜ O)

Dynamic grid display after every move

Input validation (prevents overwriting cells)

Victory and tie detection

Clean and easy-to-understand code
---------------------------------------------------
💻 How It Works

The game starts with an empty grid numbered 1–9.

Players take turns entering a number corresponding to an empty cell.

The chosen cell updates to either X or O.

After each move, the program checks:

If a player has won (row, column, or diagonal match)

Or if all cells are filled (tie)

Once the game ends, the program prints "You win!" or "Tie!"
-----------------------------------------------------------
⚙️ How to Run

Open the project in Visual Studio or VS Code.

Create a new Console App (.NET) project.

Replace the default Program.cs content with the provided code.

Run the program (press Ctrl + F5).
----------------------------------------------------------
🧾 Code Overview
Main Components:

grid → Array holding the current board state

PrintGrid() → Displays the 3×3 grid

CheckVictory() → Checks for all possible winning combinations

isPlayer1Turn → Tracks which player’s turn it is

numTurns → Counts the total number of moves
----------------------------------------------------
🧠 Example Gameplay
<img width="612" height="696" alt="Screenshot 2025-10-25 210424" src="https://github.com/user-attachments/assets/8cc9a658-747e-4cfc-bd41-a860730c010c" />
<img width="501" height="593" alt="Screenshot 2025-10-25 210413" src="https://github.com/user-attachments/assets/067fc24c-3000-4df7-9af8-acdfc02a6676" />

