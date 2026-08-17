# float-help.nvim

`float-help.nvim` displays Neovim's built-in help pages in a floating window.

It keeps the familiar `:help` workflow—including help tags and command-line
completion—while avoiding horizontal or vertical split. The floating window can be toggled and the
hidden help window retain their buffer, cursor position, and scroll position,
so you can temporarily return to your work and continue reading later.

![float-help.nvim displaying Neovim help in a floating window](assets/float-help.nvim.png)

## ✨ Features

- Ships as a single, self-contained Lua file
- Opens Neovim's native help documentation in a floating window
- Accepts the same help tags used by `:help`
- Toggles the floating window without discarding its state
- Retains the help buffer, cursor position, and scroll position while hidden
- Supports navigation to another tag without closing the float
- Provides configurable dimensions, border, title, title position, and focus

## 🪶 Deliberately simple

`float-help.nvim` is intentionally a small plugin. It's complete implementation
is contained in:

```text
lua/float-help.lua
```

That single file registers the command, creates the floating window, loads
Neovim's native help buffers, and manages retained state. The plugin does not
need a framework, a compiled component, a parser, or another Neovim plugin.

For most users, the complete configuration is one line:

```lua
require("float-help").setup()
```

This makes the plugin easy to install, audit, customize, update, or copy into a
personal Neovim configuration.

## ⚡️ Requirements

- **Neovim >= 0.9.0**
- [**nvim-treesitter**](https://github.com/nvim-treesitter/nvim-treesitter/) (optional, but highly recommended): For help syntax highlighting, install the `vimdoc` parser.

## 🛠️ Installation

<details>
<summary>lazy.nvim</summary>

<br>

```lua
{
    "guruela/float-help.nvim",
    opts = {}, -- Equivalent to require('float-help').setup(opts)
}
```

</details>

<details>
<summary>packer.nvim</summary>

<br>

```lua
use({
    "guruela/float-help.nvim",
    config = function()
        require("float-help").setup()
    end,
})
```

</details>

<details>
<summary>vim-plug</summary>

<br>

```vim
Plug 'guruela/float-help.nvim'
```

Then configure the plugin in `init.lua`:

```lua
require("float-help").setup()
```

</details>

<details>
<summary>Native packages</summary>

<br>

Clone the repository into a directory under `pack/*/start/`:

```text
~/.local/share/nvim/site/pack/plugins/start/float-help.nvim
```

Then add the setup call to your Neovim configuration:

```lua
require("float-help").setup()
```

</details>

## 🚀 Quick start

Set up the plugin:

```lua
require("float-help").setup()
```

Open a help topic:

```vim
:Fh vim.lsp
```

Run the same command again to hide the floating window:

```vim
:Fh vim.lsp
```

Alternatively, toggle the current help session explicitly:

```vim
:Fh toggle
```

Open Neovim's starting help page:

```vim
:Fh
```

## 📖 Usage

### Open a help tag

Pass any valid Neovim help tag to `:Fh`:

```vim
:Fh lua
:Fh vim.lsp
:Fh nvim_create_autocmd()
:Fh diagnostic
```

Press `<Tab>` after `:Fh ` to complete `toggle` or use Neovim's native
help-tag completion:

```vim
:Fh vim.<Tab>
```

### Open the starting help page

Calling `:Fh` without an argument opens the page shown by bare `:help`:

```vim
:Fh
```

If another help topic is retained, bare `:Fh` switches back to the starting
help page.

### Toggle the window

Use `:Fh toggle` to hide or restore the current help session without changing
its topic:

```vim
:Fh lua
" The float opens.

:Fh toggle
" The float is hidden.

:Fh toggle
" The same topic, cursor position, and scroll position are restored.
```

If no help session exists yet, `:Fh toggle` opens Neovim's starting help page.

Calling `:Fh` for the currently displayed topic toggles the floating window:

```vim
:Fh lua
" The float opens.

:Fh lua
" The float is hidden.

:Fh lua
" The same float is restored.
```

Hiding the float does not delete its help buffer. The cursor and scroll
position are restored when the window is opened again.

Bare `:Fh` behaves the same way when the starting help page is active.

### Change topics while the float is visible

Calling `:Fh` with a different tag navigates the existing floating help window
to that tag:

```vim
:Fh lua
:Fh lua-guide
```

The second command changes the topic instead of hiding the window.

### Unknown tags

An invalid tag is reported on Neovim's command line:

```text
float-help.nvim: E149: No help for unknown-tag
```

The error is handled without leaving a temporary split behind. If the floating
window is already displaying a valid page, its content remains available.

## ⚙️ Configuration

The default configuration is equivalent to:

```lua
require("float-help").setup({
    width = 0.8,
    height = 0.8,
    border = "rounded",
    title = "float-help.nvim",
    title_pos = "center",
    focus = true,
})
```

### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `number` | `0.8` | Width as a fraction of the editor |
| `height` | `number` | `0.8` | Height as a fraction of the editor |
| `border` | `string` or border table | `"rounded"` | Border accepted by `nvim_open_win()` |
| `title` | `string` or title chunks | `"float-help.nvim"` | Floating-window title |
| `title_pos` | `string` | `"center"` | Title alignment: `"left"`, `"center"`, or `"right"` |
| `focus` | `boolean` | `true` | Enter the floating window when it opens |

### Example configuration

```lua
require("float-help").setup({
    width = 0.7,
    height = 0.75,
    border = "single",
    title = " Neovim Help ",
    title_pos = "left",
    focus = true,
})
```

### Border styles

The `border` option is passed directly to `nvim_open_win()`. It accepts the
built-in styles `"none"`, `"single"`, `"double"`, `"rounded"`, `"solid"`,
`"shadow"`, and `"bold"`.

It also accepts a border table containing eight entries—or any divisor of
eight—which Neovim repeats clockwise from the top-left corner. Each entry can
be a character or a `{ character, highlight_group }` pair. Use an empty string
to hide an individual border segment.

```lua
require("float-help").setup({
    border = {
        { "╭", "FloatBorder" },
        { "─", "FloatBorder" },
        { "╮", "FloatBorder" },
        { "│", "FloatBorder" },
        { "╯", "FloatBorder" },
        { "─", "FloatBorder" },
        { "╰", "FloatBorder" },
        { "│", "FloatBorder" },
    },
})
```

### Styled title

The title can use the styled text-chunk format accepted by
`nvim_open_win()`:

```lua
require("float-help").setup({
    title = {
        { "   Help ", "FloatTitle" },
        { " — press q to close ", "Comment" },
    },
    title_pos = "left",
})
```

## 🧩 Lua API

### `setup(opts)`

Configures the plugin and registers the `:Fh` command.

```lua
require("float-help").setup({
    width = 0.8,
    height = 0.8,
})
```

Calling `setup()` alone does not open a help window.

### `open(tag)`

Opens the floating help window.

```lua
require("float-help").open("vim.lsp")
```

If the help state is currently hidden, calling `open()` without a tag restores
the retained page and view:

```lua
require("float-help").open()
```

Unlike the `:Fh` command, a tagless Lua `open()` call restores the retained
topic rather than explicitly selecting the starting help page.

### `toggle(tag)`

Opens or hides the floating help window:

```lua
require("float-help").toggle("lua")
```

If a different tag is supplied while the float is visible, the window
navigates to the new tag instead of hiding.

An empty string selects the starting help page:

```lua
require("float-help").toggle("")
```

### `hide()`

Hides the floating window while retaining its buffer and view:

```lua
require("float-help").hide()
```

Use `hide()` when the help session should be resumable.

### `close()`

Closes the floating window, deletes the retained help buffer, and clears the
saved cursor and scroll state:

```lua
require("float-help").close()
```

Use `close()` when the current floating help session should be discarded
entirely.

### State fields

The active buffer and window IDs are exposed on the module:

```lua
require("float-help").buf
require("float-help").win
```

Their possible values are:

- `require("float-help").win` is a valid window ID while the float is visible
  and `nil` while it is hidden or closed.
- `require("float-help").buf` remains a valid buffer ID while the float is
  hidden and becomes `nil` after `close()`.

Prefer the public functions over changing these fields directly.

## How state retention works

There is an important difference between hiding and closing:

```text
Visible float
     |
     | :Fh again / hide()
     v
Hidden window, retained help buffer and saved view
     |
     | :Fh again / open()
     v
Visible float at the retained cursor and scroll position
```

Calling `close()` from either state deletes the retained buffer and clears the
saved view. The next open starts a new help session.

## ⌨️ Keymaps

### Toggle the starting help page

```lua
vim.keymap.set("n", "<leader>hh", "<cmd>Fh<cr>", {
    desc = "Toggle floating help",
})
```

### Open help for the word under the cursor

```lua
vim.keymap.set("n", "<leader>hk", function()
    require("float-help").toggle(vim.fn.expand("<cword>"))
end, {
    desc = "Floating help for word under cursor",
})
```

### Hide and close mappings inside help buffers

The following autocmd adds local mappings whenever a help buffer is opened:

```lua
vim.api.nvim_create_autocmd("FileType", {
    pattern = "help",
    callback = function(event)
        vim.keymap.set("n", "q", function()
            require("float-help").hide()
        end, {
            buffer = event.buf,
            desc = "Hide floating help",
        })

        vim.keymap.set("n", "Q", function()
            require("float-help").close()
        end, {
            buffer = event.buf,
            desc = "Close floating help",
        })
    end,
})
```

## Help navigation

The floating buffer is a real Neovim help buffer, so standard help navigation
continues to work:

| Key | Action |
| --- | --- |
| `<C-]>` | Follow the help tag under the cursor |
| `<C-t>` | Jump back in the tag stack |
| `]d` | Jump to the next definition where supported |
| `gd` | Jump to a local help tag where supported |
| `/pattern` | Search the current help buffer |
| `n` / `N` | Move between search matches |

The exact mappings available can depend on the Neovim version and the user's
configuration.


## 🚨 Troubleshooting

### `:Fh` is not an editor command

Ensure `setup()` is called after the plugin is added to Neovim's runtime path:

```lua
require("float-help").setup()
```

For lazy-loaded configurations, make sure the plugin loads before invoking
`:Fh`. With lazy.nvim, using `opts = {}` is sufficient for normal startup
configuration.

### Why is the command not named `:fh`?

Neovim requires user-defined commands to start with an uppercase letter.
Consequently, the shortest valid command name is `:Fh`.

### The title is not visible

Floating-window titles are rendered as part of the border. Use a visible
border such as:

```lua
require("float-help").setup({
    border = "rounded",
})
```

Also ensure your Neovim version supports floating-window titles.

### The float does not receive focus

The default is `focus = true`. If it has been disabled, enable it explicitly:

```lua
require("float-help").setup({
    focus = true,
})
```

### A help tag cannot be found

Verify the tag with Neovim's built-in command:

```vim
:help your-tag
```

Plugin documentation must be present in Neovim's runtime path and its help
tags must have been generated for third-party documentation.

### Reset the current help session

Explicitly discard the retained buffer:

```lua
require("float-help").close()
```

The next `:Fh` invocation creates a fresh help session.

## 📚 Built-in documentation

float-help.nvim includes a conventional Neovim help file with tagged sections
for every command, option, API function, lifecycle state, and troubleshooting
topic:

```vim
:Fh float-help.nvim            " or :help float-help.nvim
:Fh :Fh                        " or :help :Fh
:Fh float-help-configuration   " or :help float-help-configuration
:Fh float-help.open()          " or :help float-help.open()
```

Plugin managers normally generate help tags automatically. For a manual
installation, run:

```vim
:helptags /path/to/float-help.nvim/doc
```

## 🔥 Development

Clone the repository:

```sh
git clone https://github.com/guruela/float-help.nvim.git
cd float-help.nvim
```

Add the local directory to Neovim's runtime path during development:

```lua
vim.opt.runtimepath:prepend("/path/to/float-help.nvim")
require("float-help").setup()
```

Alternatively, configure the local checkout directly with lazy.nvim:

```lua
{
    dir = "/path/to/float-help.nvim",
    name = "float-help.nvim",
    opts = {},
}
```

Using `dir` makes lazy.nvim load the local checkout instead of downloading the
plugin from GitHub. Replace the example path with the absolute path to your
clone, then restart Neovim or reload the plugin through lazy.nvim after making
changes.

## 🤝 Contributing

Bug reports and pull requests are welcome.

When reporting a problem, include:

- Your Neovim version
- Your plugin configuration
- The exact `:Fh` command or Lua API call used
- The complete error message
- A minimal configuration when possible

Please keep changes focused and test opening, toggling, state restoration,
invalid-tag handling, and explicit closing.

## 🔮 Future implementations

The plugin is deliberately small today, but the following additions are being
considered for future releases:

- **Multiple floating help sessions — currently in development:** Keep several
  independent help sessions and cycle forward or backward through them. Each
  session will retain its own help buffer, active tag, cursor position, scroll
  position, and navigation history while sharing a single floating-window
  interface.
- **Man page support — planned:** Open `:Man` pages in the same focused floating
  interface, with behavior consistent with floating help pages.
- **LSP documentation support — planned:** Display LSP hover and other
  language-server documentation in a persistent, toggleable floating window.

The intended direction is to preserve the plugin's single-file simplicity and
minimal setup while expanding the kinds of documentation it can display.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
