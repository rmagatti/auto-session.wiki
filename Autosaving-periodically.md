If you want to save your session on more than just exit, you could do something like the following to save every 5 minutes:

```lua
local timer = vim.loop.new_timer()
timer:start(0, 300000, vim.schedule_wrap(
  function()
    require('auto-session').auto_save_session() 
  end
))
```
