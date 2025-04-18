# 📚 Guide: UI

>[!NOTE]
> This is still considered *experimental*, so some behavior may change in the future.
>
> This wiki will be valid for the `main`(current `0.11`) branch of Neovim.

Neovim's UI can be modified using `Lua` via the `vim.ui_attach()` function. See `:h vim.ui_attach()`.

You typically start with something like this,

```lua
---@type integer Namespace for the UI(s).
local namespace = vim.api.nvim_create_namespace("ui");

vim.ui_attach(namespace, {
    ext_message = true,
    -- ext_cmdline = true
}, function (event, ...)
    --- {event}, Event name
    --- {...}, Arguments this event produces.
    --- Do stuff...
end);
```

Of course, by itself this doesn't do much. However, you can do different things based on the `event` which will be explained in the respective wiki page.

If you ever want to revert to the original UI. You can simply do it via `vim.ui_detach()`. See `:h vim.ui_detach()`.

```lua
vim.ui_detach(namespace);
```

>[!TIP]
> I recommend you checkout `:h ui.txt` before progressing further.

You can checkout the guides for the different UI elements from below,
    - [Command-line]()
    - [Messages]()

