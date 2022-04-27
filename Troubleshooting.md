# [Issue](https://github.com/rmagatti/auto-session/issues/64): `cmdheight` after restore is incorrect 
__description:__ On restore the `cmdheight` (location where _ex_ commands can be written) spans almost the full window.

![Issue: cmdheight after restore is incorrect](https://user-images.githubusercontent.com/55058351/131850590-e631d778-de33-4d3d-b839-0644d16f500e.png)

__cause:__ Floating windows are not saved correctly in sessions. This means that when a floating window is present when the session is saved the parameters of the window are saved into the session but it does not include the window being floating.

__fix:__ You can register a callback function for removing all the floating windows on save of a session. `auto-session` allows to do this by the `conf` key `pre_save_cmds`.

```lua 
function _G.close_all_floating_wins()
  for _, win in ipairs(vim.api.nvim_list_wins()) do
    local config = vim.api.nvim_win_get_config(win)
    if config.relative ~= '' then
      vim.api.nvim_win_close(win, false)
    end
  end
end

-- ...

require('auto-session').setup {
  -- ...
  pre_save_cmds = { _G.close_all_floating_wins },
  -- ...
}
```
(credits: @rockyzhang24)