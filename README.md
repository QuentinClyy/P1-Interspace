# P1 Interspace

A deep blue-green colorscheme for Neovim, tmux and WezTerm.

## Installation

Using lazy.nvim:

```lua
return {
  "QuentinClyy/P1-Interspace",
  lazy = false,
  priority = 1000,
  opts = {},
  config = function(_, opts)
    require("p1interspace").setup(opts)
    vim.cmd.colorscheme("p1interspace")
  end,
}
```

## Configuration

Defaults:

```lua
require("p1interspace").setup({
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
    snacks = true,
    fzf_lua = true,
    nvim_tree = true,
  },
})
```

`transparent` removes the editor background.

`popup_blend` sets `winblend`/`pumblend` for floating windows, from `0` (opaque) up.

## tmux

```
source-file ~/.config/tmux/p1interspace.conf
```

Also styles tmux popups and the [tpack](https://github.com/tmuxpack/tpack) UI.

For a transparent background, replace `bg=#0c1917` with `bg=default` in `p1interspace.conf`.

## WezTerm

```lua
local p1interspace = wezterm.plugin.require("https://github.com/QuentinClyy/P1-Interspace")
p1interspace.apply_to_config(config)
```

Or copy `extras/wezterm/p1interspace.toml` to `~/.config/wezterm/colors/` and set:

```lua
config.color_scheme = "P1 Interspace"
```
