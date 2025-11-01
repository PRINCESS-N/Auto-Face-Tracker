# Project Overview

This project consists of two main files:
- `facetracker.ino`: Arduino code for interfacing with hardware components.
- `main.py`: Python script for controlling and processing data.

## How to Use

### Prerequisites
- Linux operating system.
- Python installed on your system.
- Arduino IDE installed for uploading the `facetracker.ino` file to your Arduino board.

### Steps

1. **Set Up the Arduino**
   - Open the `facetracker.ino` file in the Arduino IDE.
   - Connect your Arduino board to your computer.
   - Select the correct board and port in the Arduino IDE.
   - Upload the code to the Arduino board.

2. **Run the Python Script**
   - Ensure all required Python dependencies are installed. If not, install them using:
     ```bash
     pip install -r requirements.txt
     ```
   - Run the `main.py` script:
     ```bash
     python main.py
     ```

### Notes
- Ensure the Arduino board is connected to the computer while running the Python script.
- Modify the `main.py` or `facetracker.ino` files as needed to suit your specific hardware setup.

## Troubleshooting
- If the Arduino is not detected, check the USB connection and ensure the correct port is selected in the Arduino IDE.
- If Python dependencies are missing, install them using the `pip` command.

## License
This project is open-source. Feel free to modify and distribute it as needed.