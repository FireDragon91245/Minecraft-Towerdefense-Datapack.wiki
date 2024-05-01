- All settings are done in the storage `td:settings`
- After settings are changed in `td:settings` you must apply them with `towerdefense:apply_settings` function or `/trigger ApplySettings`
- If settings are not applyed in resonable time (Configurable) settings will be reverted 
- Permision level Required (1)


***
<sup>[Tables Generated with](https://tabletomarkdown.com/generate-markdown-table/)
| NBT Path                         | NBT Format | Description                                                      | Change Setting Command                                                                                | Reference |
| -------------------------------- | ---------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | --------- |
| reinstall_confirmation_threshold | int        | Defines how many times you need to confirm the reinstall command | /data modify storage td:settings reinstall_confirmation_threshold set value {Your Confirmation Count} |           |