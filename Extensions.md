# Extensions

Here are a few simple guidelines to make an extension for Telescope:

## Examples
* [telescope-packer](https://github.com/nvim-telescope/telescope-packer.nvim.git)
* [telescope-dap](https://github.com/nvim-telescope/telescope-dap.nvim.git)

## Extension folder structure
    .
    ├── README.md                   # README for your awesome extension
    └── lua
        ├── tests                   # TODO: Layout for unit tests
        └── telescope                
            └── _extensions         # The underscore is significant
                ├─ plugin_name.lua  # Init and register your extension
                └─ plugin_name
                   ├─ file1.lua     # Break up the heavylifting in
                   ├─ file2.lua     # several files
                   └─ ...


