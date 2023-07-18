# Usage Examples with PynamicUI

PynamicUI provides a versatile and intuitive framework for building dynamic and interactive user interfaces in Python desktop applications. This page showcases various usage examples to demonstrate how to create and manage virtual elements, utilize state management, and implement hooks with PynamicUI.

## Example 1: Creating a Simple Button

```python
from pynamicui import createDom, createElement

# Create the virtual DOM
dom = createDom()

# Create a simple button
button = createElement(
    dom,
    "Button",
    props={"text": "Click Me", "command": lambda: print("Button Clicked!")},
)

# Add the button element to the virtual DOM
dom.addElement(button)

# Render the virtual DOM
dom.render()
```

In this example, we create a virtual DOM, a single `Button` element with the text "Click Me," and a command that prints a message when the button is clicked. The `dom.addElement(button)` adds the element to the virtual DOM, and `dom.render()` renders the virtual DOM to display the button in the application window.

## Example 2: Creating a Counter with State Management

```python
from pynamicui import createDom, createElement

# Create the virtual DOM
dom = createDom()

# Create a counter state with an initial value of 0
dom.useState("counter", 0)

# Create a label element to display the counter value
counter_label = createElement(
    dom,
    "Label",
    props={"text": "0"},
)

def update_counter(attr, dom, value):
    counter_label.setProp("text", str(value))

# Register the update_counter function to be called when the counter state changes
dom.setState("counter", update_counter)

# Create a button to increment the counter
increment_button = createElement(
    dom,
    "Button",
    props={"text": "Increment", "command": lambda: dom.setState("counter", dom.getState("counter") + 1)},
)

# Add the label and button elements to the virtual DOM
dom.addElement(counter_label)
dom.addElement(increment_button)

# Render the virtual DOM
dom.render()
```

In this example, we create a virtual DOM with a counter state that holds the value of the counter. The `update_counter` function updates the counter label's text with the current counter value whenever the counter state changes. A button is also provided to increment the counter using `dom.setState`.

## Example 3: Implementing a Dynamic Navigation Bar

```python
from pynamicui import createDom, createElement

# Create the virtual DOM
dom = createDom()

# Create the home navigation button
home_button = createElement(
    dom,
    "Button",
    props={"text": "Home", "command": lambda: dom.nav("home")},
)

# Create the about navigation button
about_button = createElement(
    dom,
    "Button",
    props={"text": "About", "command": lambda: dom.nav("about")},
)

# Create the navigation bar containing the buttons
nav_bar = createElement(
    dom,
    "Frame",
    children=[home_button, about_button],
)

# Add the navigation bar element to the virtual DOM
dom.addElement(nav_bar)

# Render the virtual DOM
dom.render()
```

In this example, we create a virtual DOM with two navigation buttons ("Home" and "About") and a navigation bar container. The `dom.nav()` function allows us to navigate to different pages when the buttons are clicked.

## Example 4: Using Hooks for Custom Logic

```python
from pynamicui import createDom, createElement

# Create the virtual DOM
dom = createDom()

def on_button_click(prop, element, value):
    print("Button clicked:", element.name)

# Create a button with a hook to handle click events
button = createElement(
    dom,
    "Button",
    props={"text": "Click Me", "command": lambda: print("Button Clicked!")},
)
button.useEffect(props=["", "command"], hook=on_button_click)

# Add the button element to the virtual DOM
dom.addElement(button)

# Render the virtual DOM
dom.render()
```

In this example, we create a virtual DOM with a button that includes a hook to handle click events. When the button is clicked, the `on_button_click` function is called, printing the button's name.

## Conclusion

These usage examples provide a glimpse into the capabilities and flexibility of PynamicUI in creating dynamic and responsive Python desktop applications. By leveraging virtual elements, state management, and hooks, developers can easily build rich user interfaces and craft interactive experiences with minimal effort. PynamicUI empowers developers to create custom and sophisticated user interfaces tailored to their specific application requirements. With its seamless integration with CustomTkinter, PynamicUI becomes a powerful toolset for building modern desktop applications with Python.