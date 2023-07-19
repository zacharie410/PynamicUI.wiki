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

## [Image](https://github.com/TomSchimansky/CustomTkinter/wiki/CTkImage)

The `CTkImage` element allows you to load and display images in your application using CustomTkinter.

### Arguments:

argument | value
--- | ---
light_image | PIL Image object for light mode
dark_image | PIL Image object for dark mode
size | tuple (<width in px>, <height in px>) for rendering size independent of scaling

If only `light_image` or only `dark_image` is given, the existing one will be used for both light and dark mode.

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
