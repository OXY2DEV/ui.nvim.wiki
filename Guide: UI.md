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
    ext_messages = true,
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

## ⛳ Checkpoint

You can checkout the guides for the different UI elements from below,
    - [Command-line]()
    - [Messages]()

## 📦 Portability

To make things easy to work with I tend to separate different UI event handlers to separate files.

I use a structure like this,

```txt
📂 lua
    📜 ui.lua             # Has `ui_attach()`.
    📂 ui
        📜 cmdline.lua    # Handles command-line events.
        📜 message.lua    # Handles message events.
```

I also have a [table](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui.lua#L9-L35) that maps event names to the respective files. So, you can simply modify it to your needs.

Each file has a `handle()` function to correctly handle different events, but it's not mandatory.

## 🔫 Shooting yourself in the foot

If you are like me, the chances are you are probably going to stumble in the dark for a while and that includes shooting yourself in the foot *a lot*.

So, you will have to add some "guard-rails" to the functions you will use for the UI.

Typically, this involves wrapping up functions in `pcall()`.

```lua
-- ❌ Bad
some_function();

-- ✅ Good
pcall(some_function);
```

You will also need to **schedule** things as you won't be able to do certain things on specific events(e.g. Changing buffer texts, Opening/Closing windows etc.).

```lua
-- ❌ Bad
vim.api.nvim_open_win(0, false, {});

-- ✅ Good
vim.schedule(function ()
    pcall(vim.api.nvim_open_win, 0, false, {});
end);
```

If you ever need to use `timers`, you should use `schedule_wrap()`.

```lua
---@type table
local timer = vim.uv.new_timer();

-- ❌ Bad
timer:start(50, 0, function ()
    --- Something.
end);

-- ✅ Good
timer:start(50, 0, vim.schedule_wrap(function ()
    --- Something.
end));
```

## 🛑 Handling errors

Unlike other places in Neovim, you can't simply use `vim.print()` for errors handling. Instead we can create a simple `logger` to log errors without relying on `print()`.

You can find an example logger [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/log.lua).

---

All you need for a simple logger is a `list` & `vim.inspect()`. Remember those `pcall()`s? Yeah, those ones. Turns `pcall()` outputs the error message when the function fails.

So you can do something like this,

```lua
local log = {};
local success, err = pcall(function ()
    error("Something");
end);

if not success then
    table.insert(log, err);
end
```

And that's all you need for the logger.

To export the log to a file we can use `vim.inspect()` and `io.open()`(with `:write()`, `:cloee()`);

```lua
local file = io.open("log.log", "w");

if not file then
    return;
end

for _, item in ipairs(log) do
    file:write(vim.inspect(item), "\n");
end

file:close();
```

Now, just hook it to a `keymap` or an `autocmd` and you are good to go.

