# OpenCV Tic Tac Toe Reader

A computer vision project that uses OpenCV image slicing to detect the winner of a Tic Tac Toe game and display the results to third-party applications like OBS Studio, Zoom, and other streaming platforms.

## Features

- **Real-time Game Detection**: Analyzes Tic Tac Toe board images to detect game state and winner
- **OpenCV Image Processing**: Uses advanced image slicing and computer vision techniques
- **Third-party Integration**: Stream results to OBS Studio, Zoom, and other streaming platforms
- **Winner Detection**: Automatically identifies winning patterns and game outcomes

## Requirements

- Python 3.7+
- OpenCV (cv2)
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

## Usage

[Add usage instructions here - how to run the project, what inputs it expects, etc.]

## Project Structure

```
opencv-tictactoe-reader/
├── README.md
├── requirements.txt
└── [your source files]
```

## How It Works

1. **Image Input**: Accepts images of a Tic Tac Toe game board
2. **Board Detection**: Uses OpenCV to identify and slice the game board into individual cells
3. **Cell Analysis**: Analyzes each cell to determine if it contains X, O, or is empty
4. **Winner Detection**: Evaluates all possible winning patterns (rows, columns, diagonals)
5. **Output**: Displays results and streams to configured third-party applications

## Integration with Streaming Platforms

### OBS Studio
[Add OBS integration instructions]

### Zoom
[Add Zoom integration instructions]

### Other Platforms
[Add instructions for other streaming platforms]

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

[Add your license information here]

## Author

Samuel Sleshi

## Acknowledgments

- OpenCV community for excellent documentation and tools
- Computer vision resources and tutorials that made this project possible

---

For more information or questions, please open an issue on the repository.
