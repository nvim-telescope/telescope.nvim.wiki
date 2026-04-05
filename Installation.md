# Installation

### Required plugins
* `nvim-tree/nvim-web-devicons` file icons 
### Optional but recommended
* `nvim-telescope/telescope-fzf-native.nvim` 

## Neovim Plugin Manager

Please add your preferred plugin manager.

### (NeoVim 0.12 Nightly) [vim.pack](https://neovim.io/doc/user/pack.html#vim.pack)
```lua
vim.pack.add({
  -- Telescope
    'https://github.com/nvim-telescope/telescope.nvim',
    'https://github.com/nvim-lua/plenary.nvim',                   -- Required dependency
    'https://github.com/nvim-telescope/telescope-fzf-native.nvim' -- Optional but recommended
--  'https://github.com/nvim-telescope/telescope-fzy-native.nvim' -- or this
})

```

### [packer](https://github.com/wbthomason/packer.nvim)

```lua
use {
  'nvim-telescope/telescope.nvim',
  requires = {
    'nvim-lua/plenary.nvim',
    'nvim-telescope/telescope-fzf-native.nvim' -- optional
  },
}
```

### [vim-plug](https://github.com/junegunn/vim-plug)

```vim
Plug 'nvim-telescope/telescope.nvim' 
Plug 'nvim-lua/plenary.nvim'
Plug 'nvim-telescope/telescope-fzf-native.nvim' " optional
```

### [lazy](https://github.com/folke/lazy.nvim.git)

Importing file below or directory it is contained on lazy setup.
```lua
{
    'nvim-telescope/telescope.nvim', version = '*',
    dependencies = {
        'nvim-lua/plenary.nvim',
        { 'nvim-telescope/telescope-fzf-native.nvim', build = 'make' },   -- optional but recommended
    }
}
```

## Operating System Package

Ensure that your neovim plugin manager is not managing these plugins.

### [Arch Linux](https://archlinux.org/)

* [neovim-telescope-git](https://aur.archlinux.org/packages/neovim-telescope-git)
* [neovim-telescope-opt-git](https://aur.archlinux.org/packages/neovim-telescope-opt-git)
* [neovim-telescope](https://aur.archlinux.org/packages/neovim-telescope)
<br>  (optional)
* [neovim-telescope-fzf-native-git](https://aur.archlinux.org/packages/neovim-telescope-fzf-native-git)
* [neovim-telescope-fzf-native-opt-git](https://aur.archlinux.org/packages/neovim-telescope-fzf-native-opt-git)


