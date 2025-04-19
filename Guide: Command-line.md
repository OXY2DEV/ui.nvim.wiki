# 📚 Guide: Command-line

>[!TIP]
> You can check out how I implemented this [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/cmdline.lua).

## 📞 Events

The `ext_cmdline` UI element receives the following events,

- cmdline_show, Used for updating command-line text and opening the command-line.
- cmdline_pos, Used when moving the cursor.
- cmdline_special_char, Used for showing special characters under the cursor, currently unused.
- cmdline_hide, Used when closing the command-line.
- cmdline_block_show, Used when entering `block mode`.
- cmdline_block_append, Used when adding a new line in `block mode`.
- cmdline_block_hide, Used when exiting block mode.

## 📦 Handling command-line state

> You can see how I implemented this [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/cmdline.lua#L15-L35).

>[!TIP]
> You should check out `:h ui-cmdline` to see which states each event provides.

As each event type give information regarding different states of the command-line, it's a good idea to store them in a table.

```lua
local cmd = {};

cmd.state = {
    pos = 0,       -- Cursor position.
    firstc = ":",  -- Type of command-line.
    indent = 0,    -- Indentation of the text.
    level = 1,     -- Command-line level(unused).
    prompt = nil,  -- Prompt text.

    content = {},  -- Text to show int the command-line.
};
```

## 💻 The command-line

> You can see how I implemented this [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/cmdline.lua#L209-L336).

>[!TIP]
> You can check out hoe I create the needed buffers & windows [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/cmdline.lua#L51-L88).

The command-line is basically a single window that shows the text you are writing(when in `command` mode).

You can start by creating a `scratch buffer`.

```lua
---@type integer
cmd.buf = vim.api.nvim_create_buf(false, true);
vim.bo[cmd.buf].ft = "vim";
```

Now, we will create a *hidden* window.

> Certain events prevent new windows from opening during the event period. So, we instead make a hidden window visible to get around this.

```lua
-- Note, Only floating windows can be hidden.

---@type integer
cmd.win = vim.api.nvim_open_win(cmd.buf, false, {
    relative = "editor",

    row = 0, col = 0,
    width = 1, height = 1,

    hide = false
});
```

## 📝 Command-line Text

> You can see how I implemented this [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/utils.lua#L138-L206).

The `content` key contains parts that creates the command-line text. As we are going to use `tree-sitter` for syntax highlighting we won't be using the highlight group provided there.

Each item in `content` is a **tuple**. The first item is an integer which is the `atrribute ID` for the highlight group and the second part is a `string` that will be shown.

So, we end up with something like this.

```lua
cmd.render = function ()
    local lines = {};

    -- In case a prompt is available
    if cmd.state.prompt then
        table.insert(lines, cmd.state.prompt);
    end

    local cmdline_text = "";

    for _, part in ipairs(cmd.state.content or {}) do
        cmdline_text = cmdline_text .. part[2];
    end

    table.insert(lines, cmdline_text);
    pcall(vim.api.nvim_buf_set_lines, cmd.buf, 0, -1, false, lines);

    pcall(vim.api.nvim_win_set_cursor, cmd.win, { #lines, cmd.state.pos or 0 })
    pcall(vim.api.nvim_win_set_config, cmd.win, {
        relative = "eidtor",

        row = vim.o.lines - vim.o.cmdheight - 2,
        col = 0,

        width = vim.o.columns,
        height = 1,

        hide = false
    });

    -- We need to redraw the screen manually as
    -- Neovim doesn't redraw the screen on these
    -- events.
    pcall(vim.api.nvim__redraw, {
        flush = true,
        win = cmd.win
    });
end
```

## 🔰 Handling different events

> You can see how I implemented this [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/cmdline.lua#L346-L483).

Now that we have completed drawing the command-line. We have to handle the different events,

```lua
cmd.msg_show = function (content, pos, firstc, prompt, indent, level)
    cmd.state = vim.tbl_extend("force", cmd.state, {
        content = content,
        pos = pos,
        firstc = firstc,
        prompt = prompt,
        indent = indent,
        level = level,
    });

    vim.schedule(cmd.render);
end

cmdline.cmdline_pos = function (pos, level)
    cmd.state = vim.tbl_extend("force", cmd.state, {
        pos = pos,
        level = level,
    });

    vim.schedule(cmd.render);
end

cmdline.cmdline_hide = function ()
    vim.schedule(function ()
        -- Hide the command-line window.
        pcall(vim.api.nvim_win_set_config, cmd.win, { hide = true });
    end);
end

cmd.handle = function (event, ...)
    if not cmd[event] then
        return;
    end

    pcall(cmd[event], ...);
end
```

## 🪟 Tabs

> You can see how I implemented this [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/cmdline.lua#L51-L93) and [here](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/cmdline.lua#L482-L486).

You might've noticed by now that the command-line window only shows up in the first open `tab`.

To get around this you can either,

- Delete the last window and create a new window when switching tabs(see `:h TabEnter`).
- Create a new hidden window whenever a new tab gets created.

I personally prefer the 2nd approach as it's easier to implement, but either of them should work.

