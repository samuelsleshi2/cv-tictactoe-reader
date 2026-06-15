# OpenCV Tic Tac Toe Reader

A computer vision project that uses OpenCV image slicing to detect the winner of a Tic Tac Toe game and display the results to third-party applications like OBS Studio, Zoom, and more.

## Features

- **Live Object Detection**: Analyzes Tic Tac Toe board images to detect game state and winner
- **OpenCV Image Processing**: Uses image slicing and computer vision techniques
- **Third-party Integration**: Stream results to OBS Studio, Zoom, and other streaming platforms

## Requirements

- Python 3.10+
- OpenCV
- NumPy

## Installation

1. Clone the repository:
```bash
git clone https://github.com/samuelsleshi2/opencv-tictactoe-reader.git
cd opencv-tictactoe-reader
```

2. Install the required dependencies:
```bash
pip install opencv-python numpy
```

## How It Works

1. **Image Input**: Accepts images of a Tic Tac Toe game board
2. **Board Detection**: Uses OpenCV to identify and slice the game board into individual cells
3. **Cell Analysis**: Analyzes each cell to determine if it contains X, O, or is empty
4. **Winner Detection**: Evaluates all possible winning patterns (rows, columns, diagonals)
5. **Output**: Displays the results to the virtual camera display
