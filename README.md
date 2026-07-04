# verdigris.nvim

A deep blue-green colorscheme for Neovim, with a matching tmux status line.

## Installation

Using lazy.nvim:

```lua
return {
  "QuentinClyy/verdigris.nvim",
  lazy = false,
  priority = 1000,
  opts = {},
  config = function(_, opts)
    require("verdigris").setup(opts)
    vim.cmd.colorscheme("verdigris")
  end,
}
```

## Configuration

Defaults:

```lua
require("verdigris").setup({
  transparent = false,
  popup_blend = 15,
  integrations = {
    telescope = true,
    which_key = true,
    gitsigns = true,
    cmp = true,
    blink = true,
    noice = true,
    treesitter = true,
  },
})
```

`transparent` removes the editor background.

`popup_blend` sets `winblend`/`pumblend` for floating windows, from `0` (opaque) up.

## tmux

```
source-file ~/.config/tmux/verdigris.conf
```

For a transparent background, replace `bg=#0c1917` with `bg=default` in `verdigris.conf`.
