# 💻 Mesaage

> This file explains how the [ui/message.lua](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/message.lua) file works.

You can change how the messages look by listening to the `ext_messages` events. This will however auto enables `ext_cmdline` & `ext_linegrid` too.

You would typically start with something like this,

```lua
---@type integer Namespace for the UI(s).
local namespace = vim.api.nvim_create_namespace("ui");

vim.ui_attach(namespace, {
    ext_messages = true,

    -- These are enabled automatically.
    ext_cmdine = true,
    ext_linegrid = true
}, function (event, ...)
    --- {event}, Event name
    --- {...}, Arguments this event produces.
    --- Do stuff...
end);
```

## 📥 Storing messages

Messages are stored in 2 different places, [message.visible](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/message.lua#L34-L35) and [message.history](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/message.lua#L36-L37).

`message.visible` is used for temporarily showing messages to the user and `message.history` is used for the internal message history. Both of these have the structure of a `map` where the key is the ID of the message and the value is the message itself.

An ID(see `message.id`) is used to determine the **key** used for a message.

> **Why a map instead of a list?**
> While using a list would make this simpler, the messages in `message.visible` can be removed in any order and at any time. So, using a list would mean I would need to prevent *holes* from appearing in the list and list operations tend to take more time in general.

This method also makes replacing already visible messages with new messages easier.

------

Whenever a `msg_show` event is triggered, the message gets either sent to [message.__add()](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/message.lua#L216-L274) or [message.__replace()](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/message.lua#L279-L332).

>[!IMPORTANT]
> Certain messages get redirected to special functions, e.g. [message.__list()](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/message.lua#L420-L526) for list type messages and [message.__confirm()](https://github.com/OXY2DEV/ui.nvim/blob/main/lua/ui/message.lua#L338-L416) for confirmation style messages).


## 💭 Message to text

Messages are provided by `Neovim` as lists of `{ attribute id, text, highlight id }`, unlike the command-line where we used `attribute id` we will have to use `highlight id` for the highlighting.

>[!WARNING]
> Parts of the message can have newlines(`\n`) in them! Do not directly write them to the buffer.

You can turn message data into text and highlight regions like so,

```lua
---@param id integer Highlight group ID.
---@return string Highlight group name.
local function id_to_hl (id)
    return vim.fn.synIDattr(vim.fn.synIDtrans(id), "name")
end

------------------------------------------------------------------------------

---@class part Message part.
---
---@field [1] integer Attribute ID.
---@field [2] string Message text.
---@field [3] integer Highlight group ID.

---@class hl_region A single highlight region.
---
---@field [1] integer Start byte index.
---@field [2] integer End byte index.
---@field [3] string Highlight group name.

---@alias hl_regions hl_region[] Highlight regions for a line.

------------------------------------------------------------------------------

local function process_msg (msg_parts)
    ---@type string[]
    local lines = { "" };
    ---@type hl_regions[]
    local highlights = { {} };

    ------------------------------------------------------------------------------

    --- Handles a part of the message that has no `\n`.
    ---@param part part
    local function handle (part)
        table.insert(highlights[#highlights], {
            #lines[#lines],
            #lines[#lines] + #part[2],

            id_to_hl(part[3])
        });

        lines[#lines] = lines[#lines] .. part[2];
    end

    --- Handles a part of the message that has `\n`.
    ---@param part part
    local function handle_newline (part)
        ---@type string[]
        local text_parts = vim.split(part[2], "\n", {});

        for p, text_part in ipairs(text_parts) do
            if p == 1 then
                lines[#lines] = lines[#lines] .. text_part;

                table.insert(highlights[#highlights], {
                    #lines[#lines],
                    #lines[#lines] + #text_part,

                    id_to_hl(part[3])
                });
            else
                table.insert(lines, text_part);

                table.insert(highlights], {
                    {
                        0,
                        #text_part,

                        id_to_hl(part[3])
                    }
                });
            end
        end
    end

    -- `msg_parts` is a list of message parts.

    for _, part in ipairs(msg_parts) do
        if string.match(part[2], "\n") then
            handle_newline(part);
        else
            handle(part);
        end
    end

    return lines, highlights;
end
```

You can iterate over messages and create list of lines & highlights. You can then use `vim.list_extend()` to merge them together

```lua
local lines, highlights = {}, {};

---@type integer[]
local IDs = vim.tbl_keys(mesaage.visible);
table.sort(IDs);

for _, ID in ipairs(IDs) do
	-- Assuming each entry has the following structure,
    -- {
    --     kind = "echo",
    --     content = { ... }
    -- }
	local msg_lines, msg_highlights = process_msg(message.visible[ID].content);

    lines = vim.list_extend(lines, msg_lines);
    highlights = vim.list_extend(highlights, msg_highlights);
end

vim.api.nvim_buf_clear_namespace(msg.buffer, msg.namespace, 0, -1);
vim.api.nvim_buf_set_lines(msg.buffer, 0, -1, false, lines);

for h, hl in ipairs(highlights) do
	for _, entry in ipairs(hl) do
    	-- entry[3] may sometimes be "".
    	pcall(
        	vim.api.nvim_buf_set_extmark,

            msg.buffer,
            msg.namespace,

            h - 1,
            entry[1],

            {
            	end_col = entry[2],
                hl_group = entry[3]
            }
        );
    end
end
```


