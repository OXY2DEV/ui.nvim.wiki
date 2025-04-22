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


