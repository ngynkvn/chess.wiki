Welcome to the chess wiki!

# Big Overview

## Data
* Pieces are composed of a type and color.
* Board is a class that encapsulates an 8x8 array of Piece objects.
* Move is a class that specifies two (x,y) positions to represent moving from one spot on the board to another.

These data-types will be ideally IMMUTABLE which means that they cannot be directly modified and instead must return new copies of themselves if they're to be manipulated. (i.e. Board.makeMove() should return a new Board object that can be manipulated)

## Move generator

