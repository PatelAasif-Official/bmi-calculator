# BMI Calculator

A command-line BMI calculator with a menu-driven interface, written in Python while
learning the language. It calculates Body Mass Index from height and weight,
classifies the result, and includes reference tips on weight loss and weight gain.

Originally written as the Python version of a BMI program I had already built in
Java, C, C++ and .NET during my college coursework.

## Features

- Calculates BMI from height (feet and inches) and weight in kilograms
- Classifies the result across eight categories, from severe thinness to obese class II
- Reference tips for weight loss and weight gain
- Coloured terminal output with an ASCII-art banner

## Requirements

- Python 3.6+
- `colorama`, `pyfiglet`

> **Note:** this program targets Windows. It calls `cls` to clear the screen and
> `mode 77,78` to resize the console window, neither of which works on Linux or
> macOS. On those platforms the menu still runs, but the screen will not clear.

## Installation

```bash
git clone https://github.com/PatelAasif-Official/bmi-calculator.git
cd bmi-calculator
pip install -r requirements.txt
```

## Usage

```bash
python BMI_Calculator.py
```

Choose an option from the menu. To calculate a BMI, enter your height as a single
decimal number where the whole part is feet and the decimal part is inches — `5.9`
means 5 feet 9 inches, not 5.9 feet. Then enter your weight in kilograms.

```
Enter you'r hight  : 5.9
Enter you'r Weight : 70
You'r BMI is       : 22.78
```

## Project structure

```
bmi-calculator/
├── BMI_Calculator.py    # menu, input handling, BMI classification
├── classes/
│   └── BMI.py           # BmiCalci (calculation) and Tips (advice text)
├── requirements.txt
└── README.md
```

## A note on the code

This is early practice work and the code shows it — the classification uses a long
`if`/`elif` chain, presentation and logic are mixed together, and the input format
for height is unconventional. I have left it essentially as written so the
progression stays visible. The health tips are general reference material, not
medical advice.

## Author

Patel Aasif Khan
