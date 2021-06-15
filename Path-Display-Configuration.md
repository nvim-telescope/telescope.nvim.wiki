# Path Display Configuration

Telescope offers the option for users to configure how file paths are displayed. By default, paths are displayed as the relative path from the vim root.

## Settings
`path_display` can be set to an array with a combination of any of the following values
|value|description|example with base `src/nvim/main.c`|
|---|---|---|
|hidden|hide the filepath||
|tail|only the display the filename, and not the path|main.c|
|absolute|absolute path|/home/foo/bar/nvim/src/nvim/main.c|
|shorten|only display the first character of each directory|s/n/main.c|
|smart|[TODO](https://github.com/caojoshua/telescope.nvim/pull/1)||

* `path_display` can also be set as `path_display = 'hidden'`, to hide filenames.
* Options can be combined together. Using the previous example, setting `path_display = { 'absolute', 'shorten'}` would yield `h/f/b/n/s/n/main.c`.
* Some settings will hide the changes of others. For example, with `path_display = { 'shorten', 'tail' }`, `tail` would hide the change by `shorten` and output `main.c`.

## Example Setups
global override:
```
local setup = function()
  require('telescope').setup{
    defaults = {
      path_display = {
        'shorten_path',
        'absolute',
      },
    }
  }
end
```

picker specific override:
```
lua require('telescope.builtin').find_files({path_display={'tail'}})
```
