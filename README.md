# Voice Response Assistant

A simple Python voice-response assistant that listens for text input, echoes it back, and speaks the response using `pyttsx3`.

## Features

- Uses text-to-speech via `pyttsx3`
- Prompts the user for input in the terminal
- Prints and speaks each response
- Stops when the user types `exit` or `quit`

## Requirements

- Python 3.7+
- `pyttsx3` library

## Installation

1. Clone or download the repository.
2. Install the dependency:

```bash
pip install pyttsx3
```

## Usage

Run the assistant from the repository folder:

```bash
python main.py
```

Then type a message and press Enter. The program will:

- print the echoed response
- speak the response aloud

To quit, type `exit` or `quit`.

## Project Structure

- `main.py` - main script that initializes the speech engine and handles user input

## Notes

- Make sure your system audio is configured correctly.
- If you encounter voice engine issues, verify that `pyttsx3` is installed and compatible with your Python version.
