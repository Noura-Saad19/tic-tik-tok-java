# Tic-Tac-Toe (Java)

Two-player tic-tac-toe in the console, written in 2021 as a Java OOP exercise. The board is
drawn as a 3x3 grid numbered 1-9, two players type their names, then take turns entering a
cell number, player 1 as `x` and player 2 as `o`, until someone gets three in a row or the
board fills up.

## Requirements
JDK 8 or newer (the NetBeans project targets 1.8). No dependencies.

## Build and run
    javac -d build/classes src/xo-project/*.java
    java -cp build/classes xo_project.Xo_project

The source folder is named `xo-project` but the package is `xo_project`; `javac -d` handles
that. `Xo_project.java` holds `main()` and only starts `Game`. The repo also keeps the
NetBeans Ant project (`build.xml`, `nbproject/`), and `build/classes` holds old compiled
classes.

Play it interactively: it reads the two names first (without printing a prompt), then prints
"please enter number for 1 to 9" before each move. Piping all the input at once can break it,
because `Game.readNames()` opens a second `Scanner` on System.in that may swallow the moves
after it.

## What it demonstrates
- Splitting a small game into Board, Player and Game classes
- A 2D char array as board state, with win, full and empty-cell checks
- Turn alternation, and rejecting cells that are taken or out of range

## Files
src/xo-project/Xo_project.java (main), Board.java, Game.java, Player.java, plus leftover
course scaffolding the game never uses: Person.java, Employee.java, Teacher.java,
MyInterface.java, MyInterface2.java. Also build.xml, manifest.mf and nbproject/.
