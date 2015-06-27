## Overview

This final assignment will take a lot of time to complete.  The purpose of the assignment is to practice with the design patterns you learned in the prototype assignment and with the HTML and CSS you learned in earlier assignments.  This assignment will also help you develop research skills needed to solve software development problems in general.

This assignment should take significantly more time than previous assignments.

## Assignment Folder

Place your work in a folder named _game_ inside your repository.

## Instructions

Build a Web application that lets the user play some simple game, such as Tic Tac Toe, against the computer. Your code should follow the pattern introduced in the prototype assignment.  The game should have the following screens.

- Login screen
- Menu Screen
- Credits screen
- Game screen
- Statistics screen

__login screen__

Make the login screen a stub for a functional login screen in the following manner.  Rather than interacting with an external authentication service, the login screen checks to see if the user entered the username 'alice' and the password '1234'.  If the user entered these credentials, then transition to the menu screen.

__Menu Screen__

The menu screen shows buttons that let the user transition to one of the following 4 screens:
- Login screen (via a Logout button)
- Credits screen
- Game screen
- Statistics screen

__Credits Screen__

The credits screen states who built the game and provides a button to return to the Menu screen.

__Game Screen__

The game screen let's the user play tic tac toe (or other simple game) against the computer.  In the case of tic tac toe, when the user transitions to the game screen, the application displays a 3 by 3 grid, which is initially blank. As each player takes a turn, an X or an O is added to the grid. After each turn, your code needs to check for a win or a tie. If either of these conditions are met, then the program displays the result and renders buttons to the user to either play again or return to the menu screen. In the case of a different game, you will need to think about how the game screen with function.

__Statistics Screen__

The statistics screen presents how many times the user won, lost or tied with the computer.
