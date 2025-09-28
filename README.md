Java Command-Line Sudoku Solver

This is a straightforward yet powerful Sudoku solver built in Java. It runs entirely in the command line and uses a classic backtracking algorithm to efficiently find the solution for a given 9x9 Sudoku puzzle.

The puzzle is hardcoded directly into the source file, making it easy to test different boards.

Features
Efficient Solver: Powered by a recursive backtracking algorithm to handle complex puzzles.

Console Output: Prints the solved board directly to your terminal in a clean, readable 9x9 format.

Easy to Modify: The input puzzle can be changed by simply editing the 2D array in the source code.

No Dependencies: Written in standard Java with no external libraries required.

How to Use
To use this solver, you first need to set the puzzle you want to solve inside the sudokuSolver.java file.

Edit the Board: Open sudokuSolver.java and modify the board 2D array in the main method. Use 0 to represent empty cells.

Java

public static void main(String args[]) {
    int[][] board = {
        {7, 0, 2, 0, 5, 0, 6, 0, 0},
        {0, 0, 0, 0, 0, 3, 0, 0, 0},
        // ... edit the rest of the board here
    };
    // ...
}
Compile and Run: Open your terminal, navigate to the project folder, and run the following commands.

Bash

# Compile the Java file

javac sudokuSolver.java

# Run the compiled class
java sudokuSolver

View the Output: The application will print "Solved Successfully" and display the completed 9x9 grid directly in your terminal.

How It Works: The Backtracking Algorithm
The core of this solver is a backtracking algorithm. It works by trying to place numbers in empty cells one by one and undoing its choices if they lead to a dead end.

Find an Empty Cell: Scan the board to find the next empty cell (represented by 0).

Try Numbers: For that cell, try placing numbers from 1 to 9.

Check Validity: For each number, check if it's valid in its current row, column, and 3x3 subgrid.

Recurse: If the number is valid, place it and recursively call the solver function to move to the next empty cell.

Backtrack: If the recursive path doesn't lead to a solution (i.e., it hits a dead end), undo the choice by resetting the cell to 0 and try the next number.

Solution Found: If the board is completely filled with valid numbers, the puzzle is solved.

Acknowledgements

A huge credit goes to Coding with John on YouTube. The backtracking logic used in this project was inspired by his clear and helpful tutorial on creating a Sudoku solver.

License

This project is licensed under the MIT License.
