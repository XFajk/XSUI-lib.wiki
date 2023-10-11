# xsButton Structure

`xsButton` is a structure representing a button in XSUI. It allows you to create interactive buttons with customizable appearance and behavior.

## Fields

- `unsigned int flags`: A set of flags that define the button's behavior and appearance options.
- `xsCore *core`: A pointer to the XSUI Core associated with the button.
- `xsVec2f position`: The position of the button.
- `xsVec2f size`: The size of the button.
- `xsVec2f original_size`: The original size of the button.
- `xsVec2f hover_resize_offset`: Offset for resizing when hovering.
- `xsVec2f interaction_resize_offset`: Offset for resizing during interaction.
- `float hover_resize_speed`: The speed of resizing when hovering.
- `float interaction_resize_speed`: The speed of resizing during interaction.
- `xsColor color`: The color of the button.
- `xsColor nothing_color`: The color when no interaction is happening.
- `xsColor hover_color`: The color when hovering over the button.
- `xsColor interaction_color`: The color during interaction.
- `xsFont *font`: A pointer to the font used for button text.
- `char clicked`: Flag indicating a click event.
- `char _was_clicked`: Internal flag for tracking clicks.
- `char holding`: Flag indicating that the button is being held.
- `char released`: Flag indicating that the button was released.
- `enum xsButtonState state`: The current state of the button.

## Usage

The `xsButton` structure is used to create interactive buttons within XSUI. Buttons are essential elements for building user interfaces and interactive applications. They allow for custom appearance and behavior configurations, including hover and interaction states.

---

# xsCreateButton Function

The `xsCreateButton` function is used to create a new button.

## Parameters

- `core` (xsCore*): Pointer to the XSUI Core structure associated with the button.
- `position` (xsVec2f): The position of the button.
- `size` (xsVec2f): The size of the button.
- `color` (xsColor): The initial color of the button.
- `flags` (unsigned int): A set of flags to configure button behavior and appearance.

## Returns

- `xsButton*`: A pointer to the created `xsButton` structure.

## Usage

Use the `xsCreateButton` function to create a new button with specified properties. This function allows you to customize the button's appearance and behavior by setting flags, colors, and other attributes.

Example:

```c
xsButton* button = xsCreateButton(core, (xsVec2f){100.0, 100.0}, (xsVec2f){200.0, 50.0}, XSUI_COLOR_BLUE, XSUI_BUTTON_CHANGE_COLOR_ON_HOVER | XSUI_BUTTON_CHANGE_COLOR_ON_INTERACTION);
```
# xsDrawButtonBody Function

The `xsDrawButtonBody` function is responsible for rendering the button's body.

## Parameters

- `button` (xsButton*): Pointer to the `xsButton` structure.

## Usage

Call the `xsDrawButtonBody` function to render the button's body. This function handles the rendering of the button's visual representation. It takes a pointer to the `xsButton` structure as its only parameter, allowing you to render the visual representation of the button's body.

Example:

```c
xsDrawButtonBody(button);
```

# xsDrawButtonText Function

The `xsDrawButtonText` function is used to render text on a button.

## Parameters

- `button` (xsButton*): Pointer to the `xsButton` structure.
- `text` (const char*): The text to be displayed on the button.
- `scaled` (char): A flag indicating whether the text should be scaled according to the button's size.

## Usage

Use the `xsDrawButtonText` function to render text on a button. This function is responsible for displaying text on the button's surface. It takes a pointer to the `xsButton` structure, the text to be displayed, and a flag to determine whether the text should be scaled according to the button's size.

Example:

```c
xsDrawButtonText(button, "Click Me", 1);
```
# xsUpdateButtonState Function

The `xsUpdateButtonState` function is responsible for updating the state of an `xsButton`. It handles interaction, hovering, and event processing.

## Parameters

- `button` (xsButton*): Pointer to the `xsButton` structure.
- `interaction_starter` (int): An integer that indicates the start of an interaction event.

## Usage

Use the `xsUpdateButtonState` function to manage the state of an `xsButton`. This function is responsible for handling various aspects of the button's behavior, such as interaction, hovering, and event processing.

- The `button` parameter is a pointer to the `xsButton` structure that you want to update.
- The `interaction_starter` parameter is an integer that indicates the start of an interaction event.

Example:

```c
xsUpdateButtonState(button, 0);
```
# xsFreeButton Function

The `xsFreeButton` function is used to release resources held by an `xsButton`, including its associated font and the button structure itself. It helps clean up memory and resources when you no longer need the button.

## Parameters

- `button` (xsButton*): Pointer to the `xsButton` structure that you want to release.

## Usage

Use the `xsFreeButton` function to free resources associated with an `xsButton` when it's no longer needed. This function releases memory allocated for the button's font and the button structure itself.

Example:

```c
xsFreeButton(button);
```
