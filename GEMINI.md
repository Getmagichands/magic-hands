# Magic Hands

Magic Hands lets you see and control the user's own paired computers.

- Start with `list_devices` to get a `device_id`. If there are none, use `create_pairing_code` and give the user the `setup_link`.
- For screen work, use `execute_gui_actions` and end each batch with a screenshot so you can see the result.
- For coding work, use `run_command`, `read_file`, `write_file` and `list_files`.
- Ask the user before anything that sends messages, buys, posts publicly or deletes.
