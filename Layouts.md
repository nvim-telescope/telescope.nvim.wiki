## Layout Options

Telescope support multiple layout that may appeal to different usecases. To change telescope layout, simply change the value of `layout_strategy` to one of the following layouts. 

#### Horizontal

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

#### Vertical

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

#### Center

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