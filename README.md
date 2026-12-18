# Kevin's Creamy Confections 🍦

### Python Tkinter Order Processing Application

A desktop GUI application developed using Python and Tkinter as
the final project for SDEV140: Introduction to Software Development
in Spring 2024.

The application simulates an ice cream shop's ordering process,
allowing customers to customize their selections, review their
orders, and confirm submission through an interactive interface.

## Features

- **Interactive GUI:** Four-tab interface built with Tkinter and ttk.
- **Order Identification:** Customers can enter a name for their order.
- **Dining Preferences:** Choose between dine-in and take-out.
- **Treat Selection:** Choose a cone or sundae with one, two, or
  three scoops.
- **Customizable Toppings:** Select from nine available toppings.
- **Order Confirmation:** Review selections before proceeding.
- **Order Summary:** View the complete order before submission.
- **Start Over:** Reset selections to begin another order.
- **Custom Graphics:** Personalized background and header images.

## Technologies Used

- Python
- Tkinter
- tkinter.ttk
- Python Standard Library

No third-party Python packages are required.

## Project Structure

```text
SDEV140FinalProjectGUI/
├── archive/
│   └── StrongAshleyM06FinalGUIProject.py
├── assets/
│   ├── icecream3.gif
│   └── kevinword3.png
├── src/
│   └── main.py
├── .gitignore
└── README.md
```

### Directory Descriptions

- **src/**: Contains the final version of the application.
- **assets/**: Contains the images used in the GUI.
- **archive/**: Preserves an earlier version developed during
  the course.
- **README.md**: Project documentation.
- **.gitignore**: Excludes unnecessary development files.

## Getting Started

### Prerequisites

- Python 3.12 or newer
- Tkinter support

Tkinter is generally included with standard Python installations.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/astrong1418/SDEV140FinalProjectGUI.git
   ```

2. Navigate to the project directory:

   ```bash
   cd SDEV140FinalProjectGUI
   ```

3. Run the application:

   ```bash
   python src/main.py
   ```

**Note:** The application has not yet been tested following
the repository's file reorganization.

## How to Use

1. **Start Your Order**
   - Enter a name.
   - Select dine-in or take-out.
   - Confirm your selection.

2. **Choose Your Treat**
   - Select a cone or sundae.
   - Choose one, two, or three scoops.
   - Confirm your selection.

3. **Choose Your Toppings**
   - Select any combination of the nine available toppings.
   - Review and confirm your selections.

4. **Review Your Order**
   - Review the order summary.
   - Submit the simulated order or start over.

## Project Background

This application was originally developed in Spring 2024
as part of my SDEV140 coursework.

The project provided hands-on experience with:

- Event-driven programming
- Graphical user interface development
- Functions and conditional logic
- Lists and dictionaries
- User input and interaction
- Tkinter widgets and layout management

The repository was reorganized in December 2026 to improve
file organization, documentation, and maintainability while
preserving the original coursework.

## Known Limitations

- Order submission is simulated. Orders are not saved to a
  database or transmitted to an external system.
- Required selections are not fully validated.
- The application uses a fixed window size.
- The reorganized application has not yet been fully tested.

## Potential Future Improvements

- Implement input validation for required selections.
- Refactor repetitive widget creation and reset logic.
- Improve window resizing and layout responsiveness.
- Add automated tests for order-processing logic.
- Improve accessibility and keyboard navigation.

## Author

**Ashley Strong**

Originally developed: Spring 2024  
Repository organization and documentation updated: December 2026

## Project Status

**Academic project | Repository maintenance in progress**

The application is preserved as an example of my early
Python programming experience and continued development.
