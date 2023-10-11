# XSUI - xsCore API Reference

## xsCore Structure

`xsCore` is a structure that represents the core of XSUI. It contains essential elements and functions to initialize and manage the XSUI library.

### Fields

- `xsWindow *window`: A pointer to the SDL window associated with the core.
- `xsRenderer *renderer`: A pointer to the SDL renderer for rendering graphics.
- `char exit_flag`: A flag indicating whether the core is flagged for exit.
- `unsigned long _last_time`: Stores the timestamp of the last frame.
- `float frame_time`: The time in milliseconds for a single frame.
- `xsEvent *event`: A pointer to an SDL event structure for handling events.
- `const unsigned char *keyboard_state`: An array representing the state of keyboard keys.
- `int number_of_keys`: The total number of keys on the keyboard.
- `unsigned int mouse_state`: The state of the mouse buttons.
- `xsVec2i mouse_pos`: The current position of the mouse as a 2D vector (x, y).

### Usage

The `xsCore` structure is used to initialize the XSUI library and manage its core components. It provides access to the SDL window and renderer, allows event handling, and tracks keyboard and mouse input. It is an essential component of XSUI and serves as the foundation for building graphical user interfaces (GUIs) and applications.

---

## xsInitCore Function

The `xsInitCore` function is used to initialize the XSUI Core. It sets up the SDL video subsystem, creates a window, and initializes a software renderer.

### Parameters

- `core` (xsCore*): Pointer to the XSUI Core structure to be initialized.
- `win_title` (const char*): The title of the window.
- `win_pos` (xsVec2i): Position of the window (Vec2 with x and y coordinates).
- `win_size` (xsVec2i): Size of the window (Vec2 with width and height).
- `win_flags` (Uint32): SDL window flags.

### Usage

The `xsInitCore` function is the first step in setting up the XSUI library. It initializes the SDL video subsystem, creates an SDL window, and sets up a software renderer. By calling this function, you prepare the XSUI Core for rendering and event handling.

Example:

```c
xsCore core;
char init_result = xsInitCore(&core, "My XSUI Window", (xsVec2i){100, 100}, (xsVec2i){640, 480}, SDL_WINDOW_SHOWN);
if (init_result) {
    printf("Initialization failed.\n");
    return 1;
}
```

---

## xsUpdateCoreRendering Function

The `xsUpdateCoreRendering` function is responsible for presenting the renderer's content to the window.

### Parameters

- `core` (xsCore*): Pointer to the XSUI Core structure.

### Usage

Call the `xsUpdateCoreRendering` function to update the rendering content of the XSUI Core. This function ensures that the rendered graphics are displayed on the window.

Example:

```c
xsUpdateCoreRendering(&core);
```

## xsUpdateCoreState Function

The `xsUpdateCoreState` function polls for SDL events, stores them in the core's event structure, and initializes the mouse and keyboard states.

### Parameters

- `core` (xsCore*): Pointer to the XSUI Core structure.

### Usage

Use the `xsUpdateCoreState` function to update the state of the XSUI Core. It handles event processing, including mouse and keyboard input.

Example:

```c

xsUpdateCoreState(&core);
```

## xsEventQuitCore Function

The `xsEventQuitCore` function checks if a quit event has occurred, such as window closure.

### Parameters

- `core` (xsCore*): Pointer to the XSUI Core structure.

### Returns

- `1` if the event occurs (e.g., window close).
- `0` if the event doesn't occur.

### Usage

Use the `xsEventQuitCore` function to detect quit events, which indicate the user's intention to close the application.

Example:

```c
if (xsEventQuitCore(&core)) {
    // Handle application exit
    xsFreeCore(&core);
}
```

## xsFreeCore Function

The `xsFreeCore` function releases resources held by the XSUI Core, sets the exit flag, destroys the renderer, closes the window, and quits SDL.

### Parameters

- `core` (xsCore*): Pointer to the XSUI Core structure.

### Usage

Call the `xsFreeCore` function to clean up the XSUI Core and release resources. This function is typically called when you no longer need the XSUI Core, such as during application shutdown.

Example:

```c
xsFreeCore(&core);

```

