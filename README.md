# Python Rock Paper Scissors & Real Totals

## Description

This project contains two Python programs:

1. **Rock Paper Scissors**
   - Play Rock, Paper, Scissors against the computer.
   - The computer makes a random choice.
   - Tracks wins, losses, draws, and total games played.
   - Allows multiple rounds until the user decides to stop.

2. **Real Totals**
   - Processes a list of transactions.
   - Ignores negative and zero values using the `continue` statement.
   - Calculates the total, count, and average of valid transactions.

## Project Structure

```
python-rock-paper-scissors/
│── rock_paper_scissors.py
│── real_totals.py
│── README.md
```

## How to Run

1. Make sure Python 3 is installed.
2. Open a terminal in the project folder.

Run the Rock Paper Scissors game:

```
python rock_paper_scissors.py
```

Run the Real Totals program:

```
python real_totals.py
```

# Sample Output

### Rock Paper Scissors

```
=== Rock Paper Scissors Game ===
Choose Rock, Paper, or Scissors: Rock

You chose: Rock
Computer chose: Scissors
You Win!

Do you want to play again? (yes/no): no

===== Game Summary =====
Total Games Played: 1
Wins: 1
Losses: 0
Draws: 0
```

### Real Totals

```
===== Transaction Summary =====
Valid Transactions Processed: 5
Total Amount: 6330
Number of Valid Transactions: 5
Average Transaction Amount: 1266.00
```
