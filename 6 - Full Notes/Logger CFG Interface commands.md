
| Command                           | What it does                                                                                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `CFG ID`                          | Prints the device ID, the username and the client ID.                                                                                                        |
| `CFG PW`                          | Asks for the password and echoes `*` for each character. An empty line cancels.                                                                              |
| `CFG PW <32hex>`                  | Sets the password on one line. Everything typed after `CFG PW` is echoed as `*`.                                                                             |
| `CFG STATUS`                      | Shows each slot (empty, or the last 4 characters with `[active]` / `[pending]`), which slot the next QMTCONN will use, and the last CONNACK result and code. |
| `CFG CLEAR`                       | Only prints a warning.                                                                                                                                       |
| `CFG CLEAR YES`                   | Wipes both slots and makes the logger reconnect. It then holds at `creds: NONE`.                                                                             |
| anything else starting with `CFG` | Prints the help line.                                                                                                                                        |
|                                   |                                                                                                                                                              |
 