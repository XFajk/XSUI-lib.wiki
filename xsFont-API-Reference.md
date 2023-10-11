# xsFont Structure

`xsFont` is a structure used to manage fonts for text rendering in XSUI. It provides settings for text color, background color, size, font type, and draw mode.

## Fields

- `xsColor text_color`: The color used for rendering the text.
- `xsColor bg_color`: The background color behind the text (used in shaded mode).
- `int size`: The font size.
- `xsBasicFont* font`: A pointer to the TTF font.
- `enum xsFontDrawMode draw_mode`: The mode used to render the font (solid, shaded, or blended).
- `const char *_path`: The path to the TTF font file.
- `xsVec2i current_text_size`: The size of the most recently rendered text.
- `xsCore *core`: A pointer to the XSUI core.

## Usage

The `xsFont` structure is essential for rendering text in XSUI. It allows you to specify the font's characteristics, including color, size, and draw mode. You can create and manage fonts, render text, and retrieve the size of rendered text using the functions provided in the API.

---

# xsCreateFont Function

The `xsCreateFont` function is used to create an `xsFont` structure and initialize it with the specified parameters.

## Parameters

- `core` (xsCore*): Pointer to the XSUI core.
- `path_to_ttf` (const char*): The path to the TTF font file.
- `size` (int): The font size.
- `color` (xsColor): The color for rendering the text.
- `mode` (enum xsFontDrawMode): The draw mode for rendering the font (solid, shaded, or blended).

## Usage

Use the `xsCreateFont` function to create an `xsFont` structure with the specified parameters. This function initializes the font and sets its characteristics.

Example:

```c
xsFont* font = xsCreateFont(core, "font.ttf", 16, xsColor(255, 255, 255, 255), XSUI_FONT_BLENDED);
```
# xsChangeFont Function

The `xsChangeFont` function allows you to change the font of an `xsFont` structure to a new TTF font specified by its path.

## Parameters

- `font` (xsFont*): Pointer to the `xsFont` structure.
- `path_to_ttf` (const char*): The path to the TTF font file to change to.

## Usage

You can use the `xsChangeFont` function to replace the existing font of an `xsFont` structure with a new TTF font loaded from the specified path.

Example:

```c
xsChangeFont(font, "new_font.ttf");
```

# xsDrawFont Function

The `xsDrawFont` function is used to render text on the screen using the specified `xsFont` structure.

## Parameters

- `font` (xsFont*): Pointer to the `xsFont` structure.
- `text` (const char*): The text to be rendered.
- `position` (xsVec2f): The position where the text should be rendered.

## Usage

You can use the `xsDrawFont` function to render text on the screen with the specified `xsFont`. The rendered text will appear at the specified `position`.

Example:

```c
xsFont* font = xsCreateFont(core, "font.ttf", 24, XSUI_COLOR_WHITE, XSUI_FONT_SOLID);
xsDrawFont(font, "Hello, XSUI!", (xsVec2f){100, 100});
```

# xsDrawFontScaled Function

The `xsDrawFontScaled` function is used to render scaled text on the screen using the specified `xsFont` structure.

## Parameters

- `font` (xsFont*): Pointer to the `xsFont` structure.
- `text` (const char*): The text to be rendered.
- `position` (xsVec2f): The position where the scaled text should be rendered.
- `size` (xsVec2f): The size at which the text should be rendered.

## Usage

You can use the `xsDrawFontScaled` function to render text on the screen with the specified `xsFont`, while specifying the size at which the text should be rendered. The rendered text will appear at the specified `position`.

Example:

```c
xsFont* font = xsCreateFont(core, "font.ttf", 24, XSUI_COLOR_WHITE, XSUI_FONT_SOLID);
xsDrawFontScaled(font, "Hello, XSUI!", (xsVec2f){100, 100}, (xsVec2f){48, 48});
```

# xsFontGetTextSize Function

The `xsFontGetTextSize` function is used to calculate the size of text that would be rendered by the specified `xsFont` structure without actually rendering it.

## Parameters

- `font` (xsFont*): Pointer to the `xsFont` structure.
- `text` (const char*): The text for which you want to calculate the size.

## Usage

You can use the `xsFontGetTextSize` function to obtain the dimensions (width and height) of the text that would be rendered by the specified `xsFont`, without actually rendering the text. This can be helpful when you need to measure the size of text before rendering it.

Example:

```c
xsFont* font = xsCreateFont(core, "font.ttf", 24, XSUI_COLOR_WHITE, XSUI_FONT_SOLID);
const char* text = "Hello, XSUI!";
char result = xsFontGetTextSize(font, text);
if (result) {
    printf("Failed to calculate text size.\n");
} else {
    printf("Text width: %d, Text height: %d\n", font->current_text_size.x, font->current_text_size.y);
}
```

# xsCopyFont Function

The `xsCopyFont` function creates a copy of an `xsFont` structure. This function is useful for duplicating font settings and configurations for different elements, allowing you to reuse fonts with the same properties.

## Parameters

- `font` (xsFont*): The source `xsFont` structure that you want to duplicate.

## Returns

- `xsFont*`: A new `xsFont` structure that is a copy of the source font.

## Usage

Use the `xsCopyFont` function when you need to create a copy of an existing `xsFont` structure. This can be beneficial when you want to reuse font settings for multiple elements while maintaining separate font instances.

Example:

```c
xsFont* originalFont = xsCreateFont(core, "font.ttf", 24, XSUI_COLOR_WHITE, XSUI_FONT_SOLID);
// ... (configure originalFont)

xsFont* copiedFont = xsCopyFont(originalFont);
// ... (use copiedFont)
```

# xsFreeFont Function

The `xsFreeFont` function is used to release resources associated with an `xsFont` structure, including the font itself.

## Parameters

- `font` (xsFont*): Pointer to the `xsFont` structure to be released.

## Usage

You can use the `xsFreeFont` function to clean up and release resources associated with an `xsFont` structure. This function should be called when you no longer need the font, typically during application shutdown or when you're done using the font.

Example:

```c
xsFont* font = xsCreateFont(core, "font.ttf", 24, XSUI_COLOR_WHITE, XSUI_FONT_SOLID);
// ... (use the font)
xsFreeFont(font);
```


