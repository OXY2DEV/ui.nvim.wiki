# 💻 ui.nvim

A blueprint/guide for ricing Neovim's UI using `Lua`.

## 📐 Architecture

```txt
ui.lua ─── vim.ui_attach() ┬┬─> cmdline.lua ──> handle() ──> state change ──> __render() | __close()
                           │└─> mesaage.lua ──> handle() ──> __add() | __replace() | __confirm() | __list() ──> __render() 
                           └──> popup.lua   ──> handle() ──> state change ──> __render()

                           ───> linegrid.lua ──> handle()
```

For the sake of making things easy to understand and simple to debug/test, the plugin follows a simple tree-like file structure.

It's flow is also linear(in most cases).

You can visualize the files like so,

```txt
     nvim
      ↓
plugin/ui.lua
 │    ↓
 │  ui.lua ┬┬┬─> cmdline.lua
 │         ││└─> mesaage.lua 
 │         │└──> popup.lua 
 │         └───> linegrid.lua 
 │
 │              ─>  log.lua  ─>   # Logger connects to all the files.
 │              <─ utils.lua <─   # Utilities are used by all other files.
 │
 └─> highlight.lua
```

> To prevent needing to call `setup()`, the setup function gets called in `plugin/ui.lua`. Also, everything is loaded after `VimEnter` to reduce load time.

Everything starts at the `vim.ui_attach()` function in `ui.lua`. The UI events captured by it gets sent to one of the sub-modules(`ui/cmdline.lua`, `ui/message.lua`, `ui/popup.lua`, `ui/linegrid.lua`).

A map(see [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui.lua#L9-L39)) is used to determine the sub-module an event is supposed to go to.

