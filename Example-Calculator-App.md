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
from pynamicui import createDom, createElement, createStylesheet

```

## Step 2: Create the CalculatorApp Class

Now, let's create a class called `CalculatorApp`, which will contain the logic for our calculator app. This class will handle user input, perform calculations, and display the result on the screen.

```python
class CalculatorApp:
    def __init__(self, dom):
        self.dom = dom
        self.currentValue = ""

        self.displayContainer = createElement(self.dom, "Frame", style="Container", place={"relwidth": 1, "relheight": 0.2})
        self.buttonsContainer = createElement(self.dom, "Frame", style="Container", place={"relwidth": 1, "relheight": 0.8, "rely": 0.2})

        self.buttonsContainer.setGrid(4, 5, [
            "7", "8", "9", "/",
            "4", "5", "6", "*",
            "1", "2", "3", ".",
            "0", "-", "+", "=",
            "^", "(", ")", "=",
        ])

        self.displayLabel = createElement(self.displayContainer, "Label", style="Display", props={"text": ""}, place={"relwidth": 1, "relheight": 1})

        for gridId in self.buttonsContainer.grid.keys():
            self.createButton(gridId)

    def createButton(self, gridId):
        styleName = "CalculatorButton"
        if gridId.isnumeric():
            styleName = "CalculatorNumber"
        elif gridId == "=":
            styleName = "EvaluateButton"

        createElement(self.buttonsContainer, "Button", style=styleName, props={"text": gridId, "command": lambda t=gridId: self.onButtonClick(t)}, id=gridId)

    def onButtonClick(self, text):
        if text == "=":
            try:
                result = eval(self.currentValue)
                self.displayLabel.setProp("text", str(result))
            except:
                self.displayLabel.setProp("text", "Error")
            finally:
                self.currentValue = ""
        else:
            self.currentValue += text
            self.displayLabel.setProp("text", self.currentValue)
```

## Step 3: Create the Virtual DOM and Render the App

In the main section of your code, create the virtual DOM and render the CalculatorApp component:

```python

if __name__ == "__main__":
    # Create the virtual DOM
    dom = createDom()

    # Create the stylesheet
    stylesheet = createStylesheet()
    stylesheet.addStyle("Container", {"padx": 0.05, "pady": 0.05})
    stylesheet.addStyle("Display", {"padx": 0.2, "pady": 0.2, "font": ("Helvetica", 42)})
    stylesheet.addStyle("CalculatorButton", {"padx": 0.1, "pady": 0.15, "font": ("Helvetica", 42, "bold"), "fg_color": "#2E4053"})
    stylesheet.addNestedStyle("CalculatorButton", "CalculatorNumber", {"fg_color": "#34495E"})
    stylesheet.addNestedStyle("CalculatorButton", "EvaluateButton", {"fg_color": "#1A5276"})

    # Set the stylesheet to the virtual DOM
    dom.setStylesheet(stylesheet)

    # Set the window title and size
    dom.root.title("Calculator App")
    dom.setGeometry("400x500")

    # Create the CalculatorApp with the custom grid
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