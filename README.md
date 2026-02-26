# Java Swing Animation Example

This project demonstrates a simple animation using Java Swing and multithreading.

## Description
The program creates a graphical window and draws shapes such as circles and arcs using Java's Graphics class. The shapes change size and position over time, creating a simple animation effect.

The animation runs in a separate thread using the Runnable interface.

## Features
- Java Swing graphical interface
- Basic animation using Thread
- Drawing shapes with Graphics (oval, arc)
- Dynamic text rendering

## Technologies Used
- Java
- Swing (JFrame, JPanel)
- Graphics class
- Multithreading (Runnable, Thread)

## How It Works
1. A JFrame window is created.
2. A custom JPanel class (`grafik`) is added to the frame.
3. Shapes are drawn using the `paintComponent()` method.
4. A thread continuously updates shape sizes and positions.
5. `repaint()` refreshes the screen to create animation.

## Output
The program displays animated shapes and the text **"LOVE U"** that changes size during the animation.
