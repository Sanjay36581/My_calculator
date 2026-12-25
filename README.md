# Calculator

A simple, responsive calculator web application with a modern dark interface.

![Calculator preview](calculator.png)

## Features

- Addition, subtraction, multiplication, and division
- Clear (`AC`), sign toggle (`±`), and percentage (`%`) controls
- Decimal numbers and repeated equals calculations
- Division-by-zero error handling
- Keyboard support
- Responsive layout for desktop and mobile screens
- Accessible button labels and live display updates

## How to Run

### Option 1: Open directly

1. Download or clone this repository.
2. Open `index.html` in a web browser.

### Option 2: Run with a local server

From the project directory, run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

In VS Code, you can also use the Live Server extension and open `index.html` with **Open with Live Server**.

## Controls

| Action | Button or Keyboard |
| --- | --- |
| Enter digits | `0-9` |
| Decimal point | `.` |
| Addition | `+` |
| Subtraction | `-` |
| Multiplication | `*` |
| Division | `/` |
| Calculate | `=` or `Enter` |
| Clear | `AC`, `Esc`, or `Delete` |
| Remove the last digit | `Backspace` |

## Technologies

- HTML5
- CSS3
- JavaScript
