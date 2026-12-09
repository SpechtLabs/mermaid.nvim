# mermaid.nvim

Mermaid diagrams drawn inline in Neovim, under (or beside) their source.

- Draws through kitty graphics Unicode placeholders, so it works in kitty, ghostty and
  other terminals that support them.
- Diagrams are themed from your colorscheme and redraw as you type.
- Parse errors show up as diagnostics.
- `:Mermaid view` opens a zoom/pan viewer for the diagram under the cursor.

Works in ```` ```mermaid ```` fences in markdown and in `.mmd` / `.mermaid` files.

## Requirements

- Neovim 0.12+
- A renderer on `PATH`:
  - [`mmdr`](https://github.com/1jehuang/mermaid-rs-renderer) (default): a native binary, about 0.1s per diagram
  - `mmdc` ([mermaid-cli](https://github.com/mermaid-js/mermaid-cli)): headless Chromium, seconds per
    diagram; used when `mmdr` is missing or for diagrams `mmdr` gets wrong

## Install

[lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
-- lua/plugins/mermaid.lua
return {
  {
    "SpechtLabs/mermaid.nvim",
    ft = { "markdown", "mermaid" },
    cmd = "Mermaid",
    opts = {},
    keys = {
      { "<leader>mv", "<cmd>Mermaid view<cr>", ft = { "markdown", "mermaid" }, desc = "Mermaid: view diagram" },
      { "<leader>mt", "<cmd>Mermaid toggle<cr>", ft = { "markdown", "mermaid" }, desc = "Mermaid: toggle inline" },
    },
  },
}
```

If you use snacks.nvim's image module, it draws mermaid fences as well; drop its
mermaid pattern from the markdown `images` query so each diagram is drawn once.

## Commands

| Command            | Action                                         |
| ------------------ | ---------------------------------------------- |
| `:Mermaid view`    | Open the diagram under the cursor in a viewer   |
| `:Mermaid toggle`  | Toggle inline diagrams in the current buffer    |
| `:Mermaid refresh` | Clear the render cache and redraw              |

Viewer keys: `+`/`=` and `-` zoom, `0` resets, `h`/`j`/`k`/`l` (or arrows) pan,
`H`/`J`/`K`/`L` pan by a full window, `q`/`<Esc>` close.

## Configuration

Defaults:

```lua
require("mermaid").setup({
  renderer = "mmdr", -- or "mmdc"; falls back to the other one if missing
  cmd = { mmdr = "mmdr", mmdc = "mmdc" },
  scale = 2, -- pixels rendered per terminal pixel (keeps Retina sharp)
  debounce = 150, -- ms after the last edit before redrawing
  filetypes = { "markdown", "mermaid" },
  inline = {
    enabled = true,
    layout = "auto", -- "auto" | "beside" | "below"
    max_width = 1, -- fraction of the window (<= 1) or cells (> 1)
    max_height = 0.8,
    zoom = 1,
    gap = 4, -- cells between source and a diagram beside it
  },
  viewer = { zoom_step = 1.25, pan_step = 0.25 },
  font = nil, -- mermaid fontFamily
  theme = nil, -- table merged over the derived themeVariables, or fun(vars): vars
})
```

## Development

```sh
mise run check   # stylua --check and the headless tests (render tests skip without mmdr)
```

## License

[Apache 2.0](LICENSE)
