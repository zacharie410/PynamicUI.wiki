PynamicUI provides a wide range of custom elements, each designed to enhance your Python desktop application development experience. These elements are built on top of CustomTkinter, which is an abstraction of Tkinter, allowing for seamless integration and a powerful UI toolkit. In this documentation, we'll explore each of the available elements and how to use them effectively in your applications.

## [Button](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkButton)

The `CTkButton` element is a custom implementation of the Tkinter `Button` widget, providing a clickable button with various configuration options and event handling capabilities.
#### Arguments:

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
width | button width in px
height | button height in px
corner_radius | corner radius in px
border_width | button border width in px
border_spacing | spacing between text and image and button border in px, default is 2
fg_color | forground color, tuple: (light_color, dark_color) or single color or "transparent"
hover_color | hover color, tuple: (light_color, dark_color) or single color
border_color | border color, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
text_color_disabled | text color when disabled, tuple: (light_color, dark_color) or single color
text | string
font | button text font, tuple: (font_name, size), (set negative size value for size in pixels)
textvariable | tkinter.StringVar object to change text of button
image | put an image on the button, removes the text, must be class PhotoImage
state | "normal" (standard) or "disabled" (not clickable, darker color)
hover | enable/disable hover effect: True, False
command | callback function
compound | set image orientation if image and text are given ("top", "left", "bottom", "right")
anchor | alignment of text an image in button ("n", "ne", "e", "se", "s", "sw", "w", "nw", "center")

#### Code Example
```python
from pynamicui import createDom, createElement

def button_click_handler(event):
    print("Button clicked!")

dom = createDom()

# Create a button element with a click event handler
button = createElement(dom, "Button", props={"text": "Click Me"}, place={"relwidth": 1, "relheight": 1})

def bind_click_event(prop, element, success):
    print("Mounted")
    # Bind the click event handler to the button widget
    button.widget.bind("<Button-1>", button_click_handler)

def unbind_click_event(prop, element, success):
    print("Unmounted")
    # Unbind the click event handler from the button widget
    button.widget.unbind("<Button-1>", button_click_handler)

# Bind the click event when the button mounts
button.useEffect(props=[""], hook=bind_click_event, unmount=unbind_click_event)

# Render the virtual DOM
dom.render()

```

## [CheckBox](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkCheckBox)

The `CTkCheckBox` element is a custom implementation of the Tkinter `Checkbutton` widget, allowing users to select one or more options from a set of choices.

#### Arguments:

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
width | width of complete widget in px
height | height of complete widget in px
checkbox_width | width of checkbox in px
checkbox_height | height of checkbox in px
corner_radius | corner radius in px
border_width | box border width in px
fg_color | foreground (inside) color, tuple: (light_color, dark_color) or single color
border_color | border color, tuple: (light_color, dark_color) or single color
hover_color | hover color, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
text_color_disabled | text color when disabled, tuple: (light_color, dark_color) or single color
text | string
textvariable | Tkinter StringVar to control the text
font | button text font, tuple: (font_name, size)
hover | enable/disable hover effect: True, False
state | tkinter.NORMAL (standard) or tkinter.DISABLED (not clickable, darker color)
command | function will be called when the checkbox is clicked 
variable | Tkinter variable to control or read checkbox state
onvalue | string or int for variable in checked state
offvalue | string or int for variable in unchecked state

#### Code Example
```python
from pynamicui import createDom, createElement
import customtkinter

class CheckBoxApp:
    def __init__(self, dom):
        self.dom = dom
        self.checkbox_state = customtkinter.BooleanVar()  # Use CTkBooleanVar to handle the checkbox state

        # Create a label to display the checkbox state
        self.label = createElement(
            self.dom,
            "Label",
            props={"text": "CheckBox State: "},
            place={"relwidth": 1, "relheight": 0.2}
        )

        # Create the checkbox element
        self.checkbox = createElement(
            self.dom,
            "CheckBox",
            props={"text": "Check Me", "variable": self.checkbox_state, "command": self.on_checkbox_click},
            place={"relwidth": 0.5, "relheight": 0.2, "relx": 0.25, "rely": 0.4}
        )

    def on_checkbox_click(self):
        self.label.setProp("text", f"CheckBox State: {'Checked' if self.checkbox_state.get() else 'Unchecked'}")

dom = createDom()

# Render the CheckBoxApp component
checkbox_app = CheckBoxApp(dom)

# Render the virtual DOM
dom.render()

```

## [ComboBox](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkComboBox)

The `CTkComboBox` element is a custom implementation of the Tkinter `Combobox` widget, providing a drop-down menu with selectable options.

#### Arguments:

argument | value
--- | ---
master | root, frame, top-level
width | box width in px
height | box height in px
corner_radius | corner radius in px
border_width | border width in px
fg_color | foreground (inside) color, tuple: (light_color, dark_color) or single color
border_color | border color, tuple: (light_color, dark_color) or single color
button_color | right button color, tuple: (light_color, dark_color) or single color
button_hover_color | hover color, tuple: (light_color, dark_color) or single color
dropdown_fg_color | dropdown fg color, tuple: (light_color, dark_color) or single color
dropdown_hover_color | dropdown button hover color, tuple: (light_color, dark_color) or single color
dropdown_text_color | dropdown text color, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
text_color_disabled | text color when disabled, tuple: (light_color, dark_color) or single color
font | button text font, tuple: (font_name, size)
dropdown_font | button text font, tuple: (font_name, size)
hover | enable/disable hover effect: True, False
state | "normal" (standard), "disabled" (not clickable, darker color), "readonly"
command | function will be called when the dropdown is clicked manually
variable | StringVar to control or get the current text
justify | "right", "left", "center", orientation of the text inside the entry, default is "left"

#### Code Example
```python
from pynamicui import createDom, createElement

class ComboBoxApp:
    def __init__(self, dom):
        self.dom = dom

        # Create a label to display the selected value from the ComboBox
        self.label = createElement(
            self.dom,
            "Label",
            props={"text": "Selected Value: None"},
            place={"relwidth": 1, "relheight": 0.1}
        )

        # Sample data for the ComboBox options
        options = ["Option 1", "Option 2", "Option 3", "Option 4", "Option 5"]

        # Create the ComboBox element
        self.combo_box = createElement(
            self.dom,
            "ComboBox",
            props={"values": options, "command": self.on_combo_box_select},
            place={"relwidth": 0.5, "relheight": 0.1, "relx": 0.25, "rely": 0.2}
        )

    def on_combo_box_select(self, value):
        self.label.setProp("text", f"Selected Value: {value}")

dom = createDom()

# Render the ComboBoxApp component
combo_box_app = ComboBoxApp(dom)

# Render the virtual DOM
dom.render()

```

## [Entry](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkEntry)

The `CTkEntry` element is a custom implementation of the Tkinter `Entry` widget, allowing users to input text or numeric data.

### Arguments

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
textvariable | tkinter.StringVar object
width | entry width in px
height | entry height in px
corner_radius | corner radius in px
fg_color | foreground color, tuple: (light_color, dark_color) or single color or "transparent"
text_color | entry text color, tuple: (light_color, dark_color) or single color
placeholder_text_color | tuple: (light_color, dark_color) or single color
placeholder_text | hint on the entry input (disappears when selected), default is None, don't works in combination with a textvariable
font | entry text font, tuple: (font_name, size)
state | "normal" (standard) or "disabled" (not clickable)

and the following arguments of the tkinter.Entry class:

`"exportselection", "insertborderwidth", "insertofftime", "insertontime", "insertwidth", "justify", "selectborderwidth", "show", "takefocus", "validate", "validatecommand", "xscrollcommand"`

#### Code Example
```python
from pynamicui import createDom, createElement
import customtkinter

class EntryApp:
    def __init__(self, dom):
        self.dom = dom

        # Create a StringVar to store the text from the Entry
        self.entry_text = customtkinter.StringVar()

        # Create the Entry element
        self.entry = createElement(
            self.dom,
            "Entry",
            props={"textvariable": self.entry_text},
            place={"relwidth": 0.6, "relheight": 0.1, "relx": 0.2, "rely": 0.2}
        )

        # Create the Submit button
        self.submit_button = createElement(
            self.dom,
            "Button",
            props={"text": "Submit", "command": self.on_submit},
            place={"relwidth": 0.2, "relheight": 0.1, "relx": 0.4, "rely": 0.4}
        )

    def on_submit(self):
        # Get the text from the Entry and display it
        text = self.entry_text.get()
        print(f"Submitted text: {text}")

dom = createDom()

# Render the EntryApp component
entry_app = EntryApp(dom)

# Render the virtual DOM
dom.render()
```

## [Frame](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkFrame)

The `CTkFrame` element is a custom implementation of the Tkinter `Frame` widget, serving as a container to organize other elements.
### Arguments:

argument | value
--- | ---
master | root, Frame or Toplevel
width | width in px
height | height in px
border_width | width of border in px
fg_color | foreground color, tuple: (light_color, dark_color) or single color or "transparent"
border_color | border color, tuple: (light_color, dark_color) or single color

#### Code Example
```python
from pynamicui import createDom, createElement

class FrameApp:
    def __init__(self, dom):
        self.dom = dom

        # Create the Frame element
        self.frame = createElement(
            self.dom,
            "Frame",
            place={"relwidth": 0.6, "relheight": 0.6, "relx": 0.2, "rely": 0.2},
            props={"bg_color": "lightgray", "border_width": 2, "border_color": "black"}
        )

        # Create a Label inside the Frame
        self.label = createElement(
            self.frame,
            "Label",
            props={"text": "This is a Label inside the Frame."},
            place={"relwidth": 1, "relheight": 0.2}
        )

        # Create a Button inside the Frame
        self.button = createElement(
            self.frame,
            "Button",
            props={"text": "Click Me!"},
            place={"relwidth": 0.5, "relheight": 0.2, "relx": 0.25, "rely": 0.3}
        )

dom = createDom()

# Render the FrameApp component
frame_app = FrameApp(dom)

# Render the virtual DOM
dom.render()
```

## [Image](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkImage)

The `CTkImage` element allows you to load and display images in your application using CustomTkinter.

### Arguments:

argument | value
--- | ---
light_image | PIL Image object for light mode
dark_image | PIL Image object for dark mode
size | tuple (<width in px>, <height in px>) for rendering size independent of scaling

If only `light_image` or only `dark_image` is given, the existing one will be used for both light and dark mode.

#### Code Example:
```python
from pynamicui import createDom, createElement
from PIL import Image
import customtkinter

class ImageApp:
    def __init__(self, dom):
        self.dom = dom

        # Create the CTkImage element
        self.image_button = createElement(
            self.dom,
            "Button",
            props={"image": customtkinter.CTkImage(light_image=Image.open("screenshots/counterapp.png"))},
            place={"relwidth": 0.5, "relheight": 0.5, "relx": 0.25, "rely": 0.25}
        )

dom = createDom()

# Render the ImageApp component
image_app = ImageApp(dom)

# Render the virtual DOM
dom.render()
```
## [Label](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkLabel)

The `CTkLabel` element is a custom implementation of the Tkinter `Label` widget, displaying static text or images in your application.

### Arguments:

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
textvariable | tkinter.StringVar object
text | string
width | label width in px
height | label height in px
corner_radius | corner radius in px
fg_color | foreground color, tuple: (light_color, dark_color) or single color or "transparent"
text_color | label text color, tuple: (light_color, dark_color) or single color
font | label text font, tuple: (font_name, size)
anchor |  controls where the text is positioned if the widget has more space than the text needs, default is "center"
compound | control the postion of image relative to text, default is "center, other are: "top", "bottom", "left", "right"
justify | specifies how multiple lines of text will be aligned with respect to each other: "left" for flush left, "center" for centered (the default), or "right" for right-justified
padx | extra space added left and right of the text, default is 1
pady | extra space added above and belowof the text, default is 1

and other arguments of `tkinter.Label`

#### Code Example
```python
from pynamicui import createDom, createElement

class LabelApp:
    def __init__(self, dom):
        self.dom = dom

        # Create the label element
        self.label_element = createElement(
            self.dom,
            "Label",
            props={"text": "Hello, PynamicUI!", "font": ("Arial", 20)},
            place={"relwidth": 1, "relheight": 1}
        )

dom = createDom()

# Render the LabelApp component
label_app = LabelApp(dom)

# Render the virtual DOM
dom.render()

```

## [OptionMenu](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkOptionMenu)

The `CTkOptionMenu` element is a custom implementation of the Tkinter `OptionMenu` widget, offering a dropdown menu with selectable options.

#### Arguments:

argument | value
--- | ---
master | root, frame, top-level
width | box width in px
height | box height in px
corner_radius | corner radius in px
fg_color | foreground (inside) color, tuple: (light_color, dark_color) or single color
button_color | right button color, tuple: (light_color, dark_color) or single color
button_hover_color | hover color, tuple: (light_color, dark_color) or single color
dropdown_fg_color | dropdown fg color, tuple: (light_color, dark_color) or single color
dropdown_hover_color | dropdown button hover color, tuple: (light_color, dark_color) or single color
dropdown_text_color | dropdown text color, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
text_color_disabled | text color when disabled, tuple: (light_color, dark_color) or single color
font | button text font, tuple: (font_name, size)
dropdown_font | button text font, tuple: (font_name, size)
hover | enable/disable hover effect: True, False
state | "normal" (standard) or "disabled" (not clickable, darker color)
command | function will be called when the dropdown is clicked manually
variable | StringVar to control or get the current text
values | list of strings with values that appear in the option menu dropdown
dynamic_resizing | enable/disable automatic resizing of optiomenu when text is too big to fit: True (standard), False
anchor | "n", "s", "e", "w", "center", orientation of the text inside the optionmenu, default is "w"

Code Example:
```python
from pynamicui import createDom, createElement
import customtkinter

class OptionMenuApp:
    def __init__(self, dom):
        self.dom = dom

        # Create a StringVar to store the selected option
        self.selected_option = customtkinter.StringVar()

        # Define the options for the OptionMenu
        options = ["Option 1", "Option 2", "Option 3"]

        # Create the OptionMenu element
        self.option_menu = createElement(
            self.dom,
            "OptionMenu",
            props={"variable": self.selected_option, "values": options},
            place={"relwidth": 0.5, "relheight": 0.1, "relx": 0.25, "rely": 0.4}
        )

        # Create a label to display the selected option
        self.selected_label = createElement(
            self.dom,
            "Label",
            props={"textvariable": self.selected_option},
            place={"relwidth": 0.5, "relheight": 0.1, "relx": 0.25, "rely": 0.6}
        )

dom = createDom()

# Render the OptionMenuApp component
option_menu_app = OptionMenuApp(dom)

# Render the virtual DOM
dom.render()
```

## [ProgressBar](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkProgressBar)

The `CTkProgressBar` element is a custom implementation of the Tkinter `ttk.Progressbar` widget, displaying a progress bar to represent the completion of a task.

#### Arguments:

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
width | slider width in px
height | slider height in px
border_width | border width in px
corner_radius | corner_radius in px
fg_color | foreground color, tuple: (light_color, dark_color) or single color
border_color | slider border color, tuple: (light_color, dark_color) or single color
progress_color | progress color, tuple: (light_color, dark_color) or single color
orientation | "horizontal" (default) or "vertical"
mode | "determinate" for linear progress (default), "indeterminate" for unknown progress
determinate_speed | speed for automatic progress in determinate mode started by .start(), default is 1
indeterminate_speed | speed for automatic progress in indeterminate mode started by .start(), default is 1

#### Code Example
```python
from pynamicui import createDom, createElement

def start_progress():
    progress_bar.widget.start()

def stop_progress():
    progress_bar.widget.stop()

dom = createDom()

# Create a ProgressBar element
progress_bar = createElement(
    dom,
    "ProgressBar",
    props={"mode": "determinate"},
    place={"relwidth": 0.5, "relheight": 0.1, "relx": 0.25, "rely": 0.4}
)

# Create a button to start the progress bar
start_button = createElement(
    dom,
    "Button",
    props={"text": "Start", "command": start_progress},
    place={"relwidth": 0.2, "relheight": 0.1, "relx": 0.4, "rely": 0.6}
)

# Create a button to stop the progress bar
stop_button = createElement(
    dom,
    "Button",
    props={"text": "Stop", "command": stop_progress},
    place={"relwidth": 0.2, "relheight": 0.1, "relx": 0.4, "rely": 0.75}
)

# Render the virtual DOM
dom.render()
```

## [RadioButton](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkRadioButton)

The `CTkRadioButton` element is a custom implementation of the Tkinter `Radiobutton` widget, allowing users to select a single option from multiple choices.

#### Arguments:

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
width | width of complete widget in px
height | height of complete widget in px
radiobutton_width | width of radiobutton in px
radiobutton_height | height of radiobutton in px
corner_radius | corner radius in px
border_width_unchecked | border width in unchecked state in px
border_width_checked | border width in checked state in px
fg_color | foreground (inside) color, tuple: (light_color, dark_color) or single color
border_color | border color, tuple: (light_color, dark_color) or single color
hover_color | hover color, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
text_color_disabled | text color when disabled, tuple: (light_color, dark_color) or single color
text | string
textvariable | Tkinter StringVar to control the text
font | button text font, tuple: (font_name, size)
hover | enable/disable hover effect: True, False
state | tkinter.NORMAL (standard) or tkinter.DISABLED (not clickable, darker color)
command | function will be called when the checkbox is clicked 
variable | Tkinter variable to control or read checkbox state
value | string or int value for variable when RadioButton is clicked

#### Code Example
```python
from pynamicui import createDom, createElement
import customtkinter

def on_radio_button_select(value):
    print(f"Selected: {value}")

dom = createDom()

# Create a variable to store the selected RadioButton value
selected_value = customtkinter.StringVar()

# Create a RadioButton group
radio_group = createElement(
    dom,
    "RadioButton",
    props={
        "variable": selected_value,
        "command": lambda: on_radio_button_select(selected_value.get())

    },
    place={"relheight": .2, "relwidth": 1}
)

radio_group2 = createElement(
    dom,
    "RadioButton",
    props={
        "variable": selected_value,
        "command": lambda: on_radio_button_select(selected_value.get())

    },
    place={"relheight": .2, "relwidth": 1, "rely": 0.2}
)

radio_group3 = createElement(
    dom,
    "RadioButton",
    props={
        "variable": selected_value,
        "command": lambda: on_radio_button_select(selected_value.get())

    },
    place={"relheight": .2, "relwidth": 1, "rely": 0.4}

)

# Render the virtual DOM
dom.render()

```

## [ScrollableFrame](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkScrollableFrame)

The `CTkScrollableFrame` element is a custom implementation of a scrollable frame, enabling you to display a large number of elements within a confined space.

### Arguments:

argument | value
--- | ---
master | root, Frame or Toplevel
width | width in px (inner frame dimensions)
height | height in px (inner frame dimensions)
corner_radius | corner radius in px
border_width | border width in px
fg_color | foreground color, tuple: (light_color, dark_color) or single color or "transparent"
border_color | border color, tuple: (light_color, dark_color) or single color
scrollbar_fg_color | scrollbar foreground color, tuple: (light_color, dark_color) or single color
scrollbar_button_color | scrollbar button color, tuple: (light_color, dark_color) or single color
scrollbar_button_hover_color | scrollbar button hover color, tuple: (light_color, dark_color) or single color
label_fg_color | label foreground color color, tuple: (light_color, dark_color) or single color
label_text_color | label text color, tuple: (light_color, dark_color) or single color
label_text | label text for label (title for frame)
label_font | font for label, tupel font or CTkFont
label_anchor | anchor for label, orientation of text, ("n", "ne", "e", "se", "s", "sw", "w", "nw", "center")
orientation | scrolling direction, "vertical" (default), "horizontal"

## [Scrollbar](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkScrollbar)

The `CTkScrollbar` element is a custom implementation of the Tkinter `Scrollbar` widget, providing vertical or horizontal scrolling capabilities.

#### Arguments:

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
command | function of scrollable widget to call when scrollbar is moved
width | button width in px
height | button height in px
corner_radius | corner radius in px
border_spacing | foreground space around the scrollbar in px (border)
fg_color | forground color, tuple: (light_color, dark_color) or single color or "transparent"
button_color | scrollbar color, tuple: (light_color, dark_color) or single color
button_hover_color | scrollbar hover color, tuple: (light_color, dark_color) or single color
minimum_pixel_length | minimum length of scrollbar in px
orientation | "vertical" (standard), "horizontal"
hover | hover effect (True/False)

## [SegmentedButton](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkSegmentedButton)

The `CTkSegmentedButton` element is a custom implementation of a segmented button, enabling users to choose from multiple mutually exclusive options.

#### Arguments:

argument | value
--- | ---
master | root, frame, top-level
width | box width in px
height | box height in px
corner_radius | corner radius in px
border_width | space in px between buttons and the edges of the widget
fg_color | color around the buttons, tuple: (light_color, dark_color) or single color
selected_color | color of the selected button, tuple: (light_color, dark_color) or single color
selected_hover_color | hover color of selected button, tuple: (light_color, dark_color) or single color
unselected_color | color of the unselected buttons, tuple: (light_color, dark_color) or single color or "transparent"
unselected_hover_color | hover color of unselected buttons, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
text_color_disabled | text color when disabled, tuple: (light_color, dark_color) or single color
font | button text font, tuple: (font_name, size)
values | list of string values for the buttons, can't be empty
variable | StringVar to control the current selected value
state | "normal" (standard) or "disabled" (not clickable, darker color)
command | function will be called when the dropdown is clicked manually
dynamic_resizing | enable/disable automatic resizing when text is too big to fit: True (standard), False

#### Code Example
```python
from pynamicui import createDom, createElement
import customtkinter

def on_segment_selected(value):
    print(f"Selected segment: {value}")

dom = createDom()

# Create a SegmentedButton element
segmented_button = createElement(dom, "SegmentedButton", props={
    "values": ["Option 1", "Option 2", "Option 3"],
    "variable": customtkinter.StringVar(),  # You can use a unique variable name
    "command": on_segment_selected
})

# Place the SegmentedButton element
segmented_button.place({"relx":0.1, "rely":0.1, "relwidth":0.8, "relheight":0.2})

# Render the virtual DOM
dom.render()
```

## [Slider](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkSlider)

The `CTkSlider` element is a custom implementation of the Tkinter `Scale` widget, allowing users to select a value from a range of options.

### Arguments:

argument | value
--- | ---
master | root, tkinter.Frame or CTkFrame
command | callback function, receives slider value as argument
variable | tkinter.IntVar or tkinter.DoubleVar object
width | slider width in px
height | slider height in px
border_width | space around the slider rail in px
from_ | lower slider value
to | upper slider value
number_of_steps | number of steps in which the slider can be positioned
fg_color | foreground color, tuple: (light_color, dark_color) or single color
progress_color | tuple: (light_color, dark_color) or single color or "transparent", color of the slider line before the button
border_color | slider border color, tuple: (light_color, dark_color) or single color or "transparent", default is "transparent"
button_color | color of the slider button, tuple: (light_color, dark_color) or single color
button_hover_color | hover color, tuple: (light_color, dark_color) or single color
orientation | "horizontal" (standard) or "vertical"
state | "normal" or "disabled" (not clickable)
hover | bool, enable/disable hover effect, default is True

#### Code Example
```python
from pynamicui import createDom, createElement
import customtkinter

def on_slider_change(value):
    print(f"Slider value: {value}")

dom = createDom()

# Create a Slider element
slider = createElement(dom, "Slider", props={
    "from_": 0,  # Minimum value
    "to": 100,   # Maximum value
    "variable": customtkinter.IntVar(),  # You can use a unique variable name
    "command": on_slider_change
})

# Place the Slider element
slider.place({"relx":0.1, "rely":0.1, "relwidth":0.8, "relheight":0.1})

# Render the virtual DOM
dom.render()

```

## [Switch](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkSwitch)

The `CTkSwitch` element is a custom implementation of a switch or toggle button, allowing users to turn an option on or off.

#### Arguments:

argument | value
--- | ---
master | master widget 
width | width of complete widget in px
height | height of complete widget in px
switch_width | width of switch in px
switch_height | height of switch in px
corner_radius | corner radius in px
border_width | box border width in px
fg_color | foreground (inside) color, tuple: (light_color, dark_color) or single color
border_color | border color, tuple: (light_color, dark_color) or single color or "transparent" default is "transparent"
progress_color | color of switch when enabled, tuple: (light_color, dark_color) or single color or "transparent"
button_color | color of button, tuple: (light_color, dark_color) or single color
button_hover_color | hover color of button, tuple: (light_color, dark_color) or single color
hover_color | hover color, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
text | string
textvariable | Tkinter StringVar to control the text
font | button text font, tuple: (font_name, size)
command | function will be called when the checkbox is clicked or .toggle() is called
variable | Tkinter variable to control or read checkbox state
onvalue | string or int for variable in checked state
offvalue | string or int for variable in unchecked state
state | "normal" (standard) or "disabled" (not clickable)

#### Code Example
```python
from pynamicui import createDom, createElement
import customtkinter

def on_switch_toggle():
    print("Switch toggled")

dom = createDom()

# Create a Switch element
switch = createElement(dom, "Switch", props={
    "variable": customtkinter.BooleanVar(),  # You can use a unique variable name
    "command": on_switch_toggle
})

# Place the Switch element
switch.place({"relx":0.4, "rely":0.1, "relwidth":0.2, "relheight":0.1})

# Render the virtual DOM
dom.render()

```

## [Textbox](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkTextbox)

The `CTkTextbox` element is a custom implementation of a multiline text input field, enabling users to enter and edit larger amounts of text.

#### Arguments:

argument | value
--- | ---
master | root, frame, top-level
width | box width in px
height | box height in px
corner_radius | corner radius in px
border_width | border width in px
border_spacing | minimum space between text and widget border, default is 3. Set to 0 for the text to touch the widget border (if corner_radius=0)
fg_color | main widget color, tuple: (light_color, dark_color) or single color or "transparent"
border_color | border color, tuple: (light_color, dark_color) or single color
text_color | text color, tuple: (light_color, dark_color) or single color
scrollbar_button_color | main color of scrollbar, tuple: (light_color, dark_color) or single color
scrollbar_button_hover_color | hover color of scrollbar, tuple: (light_color, dark_color) or single color
font | text font, tuple: (font_name, size)
activate_scrollbars | default is True, set to False to prevent scrollbars from appearing
state | "normal" (standard) or "disabled" (not clickable, read-only)
wrap | how to wrap text at end of line, default is 'char', other options are 'word' or 'none' for no wrapping at all and horizontal scrolling

and the following arguments of the tkinter.Text class:

`"autoseparators", "cursor", "exportselection", "insertborderwidth", "insertofftime", "insertontime", "insertwidth", "maxundo", "padx", "pady", "selectborderwidth", "spacing1", "spacing2", "spacing3", "state", "tabs", "takefocus", "undo", "xscrollcommand", "yscrollcommand"`

#### Code Example:
```python
from pynamicui import createDom, createElement

dom = createDom()

# Create a Textbox element
textbox = createElement(dom, "Textbox", props={
    "font": ("Arial", 12),
    "wrap": "word"  # Word wrap the text
})

# Place the Textbox element
textbox.place({
    "relx": 0.1,
    "rely": 0.1,
    "relwidth": 0.8,
    "relheight": 0.6
})

def mounted(_, element, didMount):
    textbox.widget.insert("0.0", "new text to insert")  # insert at line 0 character 0
    textbox.widget.configure(state="disabled")  # configure textbox to be read-only

textbox.useEffect([""], hook=mounted)

# Render the virtual DOM
dom.render()
```