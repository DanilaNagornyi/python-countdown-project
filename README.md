<div align="center">

# ⏰ Countdown Project

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Hourglass%20Done.png" alt="Countdown" width="150" height="150"/>

**A simple Python toolkit for time calculations and deadline tracking**

[![Python](https://img.shields.io/badge/Python-3.6+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

</div>

---

## 📋 Overview

Countdown Project is a lightweight Python application that helps you convert time units and track deadlines. Perfect for learning Python basics or quickly calculating time conversions.

## ✨ Features

- **📅 Days Converter**: Convert days into hours or minutes
- **⏳ Deadline Tracker**: Calculate remaining time until your goal deadline
- **✅ Input Validation**: Handles invalid inputs gracefully
- **🔄 Interactive Loop**: Continuous conversion mode with exit option

## 🚀 Getting Started

### Prerequisites

- Python 3.6 or higher

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd countdown-project
```

2. No additional dependencies required!

## 💻 Usage

### Days to Units Converter

Convert days into hours or minutes with an interactive interface:

```bash
python main.py
```

**Input format:** `days:unit`

**Examples:**
```
> 5:hours
5 days are 120 hours

> 3:minutes
3 days are 4320 minutes

> exit
(exits program)
```

**Supported units:**
- `hours` - Convert days to hours
- `minutes` - Convert days to minutes

### Deadline Countdown

Calculate time remaining until your goal deadline:

```bash
python time-till-deadline.py
```

**Input format:** `goal:DD.MM.YYYY`

**Example:**
```
> Learn Python:31.12.2026
Dear user! Time remaining for your goal: Learn Python is 7320 hours
```

## 📁 Project Structure

```
countdown-project/
├── main.py                  # Interactive days converter
├── helper.py                # Conversion and validation functions
├── time-till-deadline.py    # Deadline countdown calculator
└── README.md                # This file
```

## 🛠️ Technical Details

### `helper.py`
- `days_to_units(num_of_days, conversion_unit)`: Converts days to specified unit
- `validate_and_execute(days_and_unit_dictionary)`: Validates input and performs conversion

### Input Validation
- ✅ Positive integers only
- ❌ Rejects zero values
- ❌ Rejects negative numbers
- ❌ Handles non-numeric inputs

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created as a learning project for Python fundamentals.

---

<div align="center">

**⭐ Star this repo if you find it helpful!**

</div>
