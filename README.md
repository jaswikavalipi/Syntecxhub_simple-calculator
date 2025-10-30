Command-line Calculator
A simple Python command-line calculator that supports basic arithmetic operations: addition, subtraction, multiplication, and division.
The program accepts user input, parses numbers and operators, validates input, and displays the result.
It also includes a menu to perform repeated calculations or exit, and provides clear error handling (like divide-by-zero).

🚀 Features


Supports +, -, *, and / operations


Handles invalid input gracefully


Prevents division by zero


Allows clearing and restarting calculations


Simple and user-friendly menu system


Calculation logic separated into functions for easy testing



🧩 How It Works


The program displays a menu with options to perform a calculation or exit.


The user enters an arithmetic expression (e.g., 12 + 5).


The input is parsed to extract the numbers and operator.


The result is calculated and displayed.


The user can continue performing calculations or exit the program.



💻 Example Usage
Simple Command-line Calculator
------------------------------
Choose an operation or type 'exit' to quit.

Enter expression: 8 * 5
Result: 40.0

Enter expression: 10 / 0
Error: Cannot divide by zero!

Enter expression: clear
Calculator cleared!

Enter expression: exit
Goodbye!


🧱 Project Structure
calculator.py     # Main program file
README.md         # Project description and usage guide


🧠 Key Concepts Used


Functions for modular design


Loops and conditional statements


Exception handling (try/except)


String parsing and user input handling



🏃‍♂️ How to Run


Clone this repository:
git clone https://github.com/yourusername/command-line-calculator.git



Navigate to the project folder:
cd command-line-calculator



Run the program:
python calculator.py




🧾 License
This project is open-source and available under the MIT License.
