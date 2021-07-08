## Layout Options

Telescope support multiple layout that may appeal to different usecases. To change telescope layout, simply change the value of `layout_strategy` to one of the following layouts:

#### `horizontal`

```
   +-----------------+---------------------+
   |                 |                     |
   |     Results     |                     |
   |                 |       Preview       |
   |                 |                     |
   +-----------------|                     |
   |     Prompt      |                     |
   +-----------------+---------------------+
```

#### `vertical`

    +-----------------+
    |    Previewer    |
    |    Previewer    |
    |    Previewer    |
    +-----------------+
    |     Result      |
    |     Result      |
    |     Result      |
    +-----------------+
    |     Prompt      |
    +-----------------+

#### `center`

    +--------------+
    |    Preview   |
    +--------------+
    |    Prompt    |
    +--------------+
    |    Result    |
    |    Result    |
    |    Result    |
    +--------------+

Center Prompt + Result on the screen. Preview takes remaining vertical space if used.

#### Flex

The flex layout is a combination of vertical and horizontal depending on screen width.

## Layout Defaults
All of the settings below can be set inside of the `layout_defaults` setting in order to override default Telescope behavior. They can be set for both vertical and horizontal configurations, see the README's sample config for what the overrides would look like.

#### width_padding
How many cells to pad the width of Telescope's layout window

#### height_padding
How many cells to pad the height of Telescope's layout window

#### preview_width
Change the width of Telescope's preview window

#### mirror (default is false)
Flip the view of the current layout:
- If using horizontal: setting mirror to `true` will swap the location of the results/prompt window and preview window
- If using vertical: setting mirror to `true` will swap the location of the results and prompt windows

#### scroll_speed
Change the speed when scrolling through the previewer. Defaults to half of the previewer height.