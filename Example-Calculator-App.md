# Calculator App Tutorial with PynamicUI

In this tutorial, we will create a simple calculator app using PynamicUI, a lightweight Python library that provides a dynamic user interface (UI) framework. We will build a virtual DOM with UI elements, handle user input, and display the result of the calculations.

![App](https://github.com/zacharie410/PynamicUI/blob/main/examples/screenshots/calculatorapp.png?raw=true)

## Prerequisites

Before getting started, make sure you have Python and PynamicUI installed on your system. If you don't have PynamicUI installed, you can install it using pip:

```bash
pip install pynamicui
```

## Step 1: Import the Required Modules

First, import the necessary modules to create the virtual DOM and UI elements:

```python
from pynamicui import createDom, createElement
```

## Step 2: Create the CalculatorApp Class

Now, let's create a class called `CalculatorApp`, which will contain the logic for our calculator app. This class will handle user input, perform calculations, and display the result on the screen.

```python
class CalculatorApp:
    def __init__(self, dom):
        self.dom = dom
        self.current_value = ""  # Variable to store the current value entered by the user

        # Create a label to display the current value
        self.display_label = createElement(self.dom, "Label", props={"text": ""}, place={"relwidth": 1, "relheight": 0.2})

        # Create the buttons for numbers and operators
        button_texts = [
            "7", "8", "9", "/",
            "4", "5", "6", "*",
            "1", "2", "3", "-",
            "0", ".", "=", "+"
        ]
        for i, text in enumerate(button_texts):
            self.create_button(text, i // 4, i % 4)

    def create_button(self, text, row, column):
        createElement(self.dom, "Button", props={"text": text, "command": lambda: self.on_button_click(text)}, place={"relwidth": 0.25, "relheight": 0.2, "relx": 0.25 * column, "rely": 0.2 * row + 0.2})

    def on_button_click(self, text):
        if text == "=":
            try:
                # Evaluate the expression and display the result
                result = eval(self.current_value)
                self.display_label.setProp("text", str(result))
            except:
                # Handle any errors in the expression
                self.display_label.setProp("text", "Error")
            finally:
                self.current_value = ""
        else:
            # Update the current value with the button clicked
            self.current_value += text
            self.display_label.setProp("text", self.current_value)
```

## Step 3: Create the Virtual DOM and Render the App

In the main section of your code, create the virtual DOM and render the CalculatorApp component:

```python
# Create the virtual DOM
dom = createDom()

# Set the window size
dom.setGeometry("400x500")

# Render the CalculatorApp component
calculator_app = CalculatorApp(dom)

# Render the virtual DOM
dom.render()
```

## Step 4: Run the Calculator App

Save the code in a Python file (e.g., `calculator_app.py`) and run it using the following command:

```bash
python calculator_app.py
```

You should now see a simple calculator app with a label to display the current value and buttons for numbers and operators. You can click on the buttons to input numbers and perform calculations. When you click on the "=" button, it will evaluate the expression and display the result on the label.

Congratulations! You have successfully created a basic calculator app using PynamicUI.

## Conclusion

In this tutorial, we learned how to build a simple calculator app using PynamicUI. We created a virtual DOM, added UI elements like labels and buttons, and handled user input to perform calculations. With PynamicUI, you can easily create dynamic and interactive user interfaces for your Python applications. Feel free to explore more features of PynamicUI to enhance your apps further. Happy coding!