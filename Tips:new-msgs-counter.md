In this tip we will see how to set up a new messages counter using a simple
file.  It is also possible to use sockets ([ncat](https://nmap.org/ncat/),
[netcat](https://nc110.sourceforge.io/),
[socat](http://www.dest-unreach.org/socat/)…) but it requires a bit more
configuration.

## Server

### Count new messages

For this we will need [`jq`](https://stedolan.github.io/jq/), a CLI JSON
processor.

```console
himalaya --output json search NEW | jq -r '.response|length' >> /tmp/himalaya-counter
```

This command counts the number of new messages and put the result in a file.

*As described in the [IMAP RFC](https://tools.ietf.org/html/rfc3501#page-49),
`NEW` is an alias for `RECENT AND UNSEEN`. If you want to count all unseen
messages, you can replace the search query with `NOT SEEN` or `UNSEEN`.*

### Set up Himalaya watcher

Now we need to run this command every time changes occur on the IMAP server.
Add to your Himalaya config: 

```toml
watch-cmds = ["/path/to/himalaya --output json search NEW | jq -r '.response|length' >> /tmp/himalaya-counter"]
```

### Set up service

The last step is to run `himalaya watch` as a service. Here an example with
[systemd](https://en.wikipedia.org/wiki/Systemd):

```ini
# ~/.config/systemd/user/himalaya-watcher.service

[Unit]
Description=Himalaya account watcher
After=network.target

[Service]
ExecStart=/path/to/himalaya watch
Environment=RUST_LOG=debug
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

```console
systemctl --user enable himalaya-watcher
systemctl --user start  himalaya-watcher

# To see the logs:
systemctl --user status himalaya-watcher
journalctl --user -u himalaya-watcher -f
```

## Clients

Basically, you just need to `tail -fn 1 /tmp/himalaya-counter`.

### [Waybar](https://github.com/Alexays/Waybar)

This custom module shows a `📫` if the counter is greater than 0:

```json
// ~/.config/waybar/config

"custom/himalaya": {
  "exec": "tail -fn 1 /tmp/himalaya-counter | xargs -I {} sh -c 'if [ {} -gt 0 ]; then echo 📫; else echo; fi'",
  "format": "{} "
  "tooltip": false,
},
```

### [Polybar](https://github.com/polybar/polybar)

This custom module shows a `📫 n` if the counter is greater than 0:

```json
# ~/.config/polybar/config

[module/himalaya]
type = custom/script
exec = tail -fn 1 /tmp/himalaya-counter | xargs -I {} sh -c 'if [ {} -gt 0 ]; then echo 📫 {}; else echo; fi'
tail = true
```

### (Neo)vim status line

This one requires a bit more configuration. You need to run the `tail` command
in a job to avoid lags.

Here an example on Vim8+:

```vim
let s:counter = ""

function HimalayaCounter()
  return s:counter == 0 ? '' : printf(' [📫 ×%d]', s:counter)
endfunction

function s:handle_counter(chan_id, data)
  let s:counter = +a:data
endfunction

augroup himalaya
  autocmd VimEnter * call job_start(['/bin/sh', '-c', 'tail -fn 1 /tmp/himalaya-counter'], {'in_mode': 'nl', 'out_mode: 'nl', 'out_cb': function('s:handle_counter')})
augroup END
```

And on Neovim:

```vim
let s:counter = ""

function HimalayaCounter()
  return s:counter == 0 ? '' : printf(' [📫 ×%d]', s:counter)
endfunction

function s:handle_counter(chan_id, data, name)
  let s:counter = +a:data
endfunction

augroup himalaya
  autocmd VimEnter * call jobstart('tail -fn 1 /tmp/himalaya-counter', {'on_stdout': function('s:handle_counter')})
augroup END
```

Now you can add the counter to your status line:

```vim
set statusline+=%{HimalayaCounter()}
```

### LunarVim status line

Requires this [file watch lib](https://github.com/rktjmp/fwatch.nvim)

Add these to your `~/.config/lvim/config.lua`
```lua
lvim.plugins = {
  ...
  {
    'rktjmp/fwatch.nvim',
  },
  ...
}

-- himalaya
local email_num = 0
local function himalayacounter()
    local handle = io.popen("tail -n 1 /tmp/himalaya-counter")
    if handle then
      local result = handle:read("*a")
      return result
    end
end
local function himalaya_status()
  local res = ""
  email_num = himalayacounter()
  res = string.format('📫 %d', email_num)
  return res
end

local components = require("lvim.core.lualine.components")
lvim.builtin.lualine.sections.lualine_c = {
  himalaya_status
}

local fwatch = require('fwatch')
fwatch.watch("/tmp/himalaya-counter", {
  on_event = function()
    email_num = himalayacounter()
  end
}
```
The effect would look like this:
![image](https://user-images.githubusercontent.com/19216598/166136414-5643a19f-d32f-4f52-b145-fac9afaf93da.png)

I use *`UNSEEN`*, if you use *`NEW`* in `watch_cmds` you need change:
```lua
email_num = himalayacounter()
```
to
```lua
email_num = email_num + himalayacounter()
```
