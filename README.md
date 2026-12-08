# Calculator

A simple, responsive calculator built with HTML, CSS, and JavaScript.

## Features

- Addition, subtraction, multiplication, and division
- Decimal numbers and positive/negative values
- Percentage calculations
- Backspace support with keyboard
- Keyboard input
- Calculation history stored for the current browser tab
- Responsive calculator-style interface

## Getting Started

No installation or build step is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/FathimaMinhaZain/calculator.git
   cd calculator
   ```

2. Open `index.html` in a web browser.

You can also serve the project locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Usage

Use the on-screen buttons or your keyboard:

| Action | Key |
| --- | --- |
| Digits | `0-9` |
| Add | `+` |
| Subtract | `-` |
| Multiply | `*` |
| Divide | `/` |
| Decimal point | `.` |
| Calculate | `Enter` or `=` |
| Clear | `Escape` or `Delete` |
| Erase last digit | `Backspace` |

Select the history button to view calculations made during the current browser session. Use the calculator icon on the history page to return to the calculator.

## Project Structure

```text
.
├── index.html       # Calculator interface
├── script.js        # Calculator logic and keyboard controls
├── history.html     # Calculation history page
├── history.js       # History rendering
├── styles.css       # Application styles
└── icons/           # Interface icons
```
