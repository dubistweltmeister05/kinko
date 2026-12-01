[[Rhygen Firmware]]

What is the best way to store passwords on an MCU? Or even before that, what's an acceptable way of computing one to begin with? 

I am pretty sure that I want to base the computing on the Client_ID or the Device_ID of the MCU. I'll prefer the client ID, simply because it is 8 characters long, and any compute on that will render a password of length that I can actually remember. But then again, cybersecurity should not care about how much I can or cannot remember. 

We may even go with the full device ID, if that offers a stronger password outcome. The question here, is how do we create it. What algos are the standard when it comes to creating the password. How is the strength of the output of the password algo determined? Let's find out. 

## Prompt 1 
I am looking to make the MQTT connection a little more secure by adding a username and password based auth to the connection that we establish with my server. I need to design a secure mechanism for generating a username and password combination that shall live on the MCU and can be reused to connect to the MQTT broker that lives on my server upon an MCU reboot. 

I am certain that the client_ID that we are using for now is an acceptable username as well. The problem is with the password. What is the standard way of doing this? And say that I want the password to be generated via some algo that takes the Client_ID or even the longer, Device_ID (from which the first 8 chars are considered as the client_ID) and outputs a unique password for that input. 

Then, this shall be used to connect to the broker that is setup on the server. 

 Naturally, I'll need a way to output the username and password atleast once, so that I can add the pair to my server config as a part of the allowed devices for a connection. 

---
New update - there is a provisioning script already in the server config, that does the password generation for us. We need to give it the Device_ID, which is the client_ID in the firmware of the logger. 8 hex digits is the input to the provisioning script and the password is the output. 

We, can setup a ceremony , where debug_uart shall be used to -
1. print out the client_id, that shall be given to the provisioning script for it to give us the password. 
2. manually enter said password into the device. 

Now, that seems to be an acceptable workflow, but we need to figure out where to store the password in the firmware. Also, we need to make the password configurable via an SMS, and trigger the reconnect loop once we do update the whole thing. 
 
  --- 

## Claude's Plan
# MQTT broker credentials: storage and provisioning

Status: **proposed**, not implemented yet. Branch: `feat/new-server-vNext`.
## 1. Purpose
vNext loggers log in to `mqtt.rhygentech.com` with a username and a password. The password is made on the server side by `provision.py`. It is never generated on the logger. This document covers:
- where the logger keeps the password,
- how it gets there (a bench ceremony over the debug UART, or an SMS),
- how the logger changes to a new password without locking itself out.
## 2. Credentials
The values below come from `provision.py`'s login sheet. The firmware must match them exactly.

| Field          | Value                                                                                            | Example        |
| -------------- | ------------------------------------------------------------------------------------------------ | -------------- |
| Device ID      | CRC32 of the 96-bit chip UID, 8 uppercase hex characters (`compute_device_id()` in `app_main.c`) | `4B010EA4`     |
| Client ID      | `LOG_` + device ID                                                                               | `LOG_4B010EA4` |
| Username       | Device ID on its own, **without** `LOG_`                                                         | `4B010EA4`     |
| Password       | `HMAC-SHA256(device key, device ID)`, first 32 characters, **lowercase hex**                     | `9f3c…a3f1`    |
| Publish topics | `logger/<id>/log`, `logger/<id>/status`                                                          |                |
| Broker         | `mqtt.rhygentech.com:1883`, TLS off (for now)                                                    |                |

- **Where the device key lives:** only in AWS SSM Parameter Store. It is never in the firmware.
- **Where the password lives:** the logger stores the password itself. It has no way of computing it.
- **Lost passwords:** the password is derived, so `provision sheet <id>` prints it again whenever needed.
## 3. Where the password is stored: RTC backup registers
The STM32F446 has 20 × 32-bit RTC backup registers (`RTC_BKP_DR0`–`DR19`, 80 bytes). They are kept alive by VBAT.
**Why they were chosen:**
- **Size:** the password fits as 16 raw bytes. Two slots plus a header use 12 registers.
- **Writing:** each write is a plain register write, so there is no erase, no CPU stall and no wear.
- **Reflashing:** the registers survive resets, reflashing and full chip erases, so a firmware update doesn't need re-provisioning.
- **Flash:** no flash sector has to be reserved.

**Alternatives that were rejected:**

| Option                     | Reason it was rejected                                                                 |
| -------------------------- | -------------------------------------------------------------------------------------- |
| Flash sector 7 (128 KB)    | Wastes a large sector. A full chip erase wipes it. Erasing it stops the CPU for 1–2 s. |
| A 16 KB flash sector       | Needs the linker script split around the sector. Costs 16–32 KB in practice.           |
| One-time-programmable area | A password change by SMS would use up its 16 write-once blocks.                        |
| EC200 file system          | Adds an extra async AT sequence at boot before the logger can connect.                 |
| SD card                    | Can be removed and read on any PC.                                                     |
### 3.1 Register map

| Register  | Contents                                                                                          |
| --------- | ------------------------------------------------------------------------------------------------- |
| DR0       | Not used. Kept free for the RTC (e.g. a "time was set" flag).                                     |
| DR1–DR4   | Slot A: password, 16 bytes                                                                        |
| DR5       | Slot A: CRC32 over (slot index, password)                                                         |
| DR6–DR9   | Slot B: password, 16 bytes                                                                        |
| DR10      | Slot B: CRC32 over (slot index, password)                                                         |
| DR11      | Header: bits 31:16 = magic `0xC7ED`, bit 0 = active slot (0 = A, 1 = B), bit 1 = pending is valid |
| DR12–DR19 | Free (later: SMS sender whitelist, provisioning counter, …)                                       |

A slot is **valid** when its CRC matches. The CRC covers the slot index, so slot A's contents can never pass as slot B's.
### 3.2 Write order
A new password always goes into the **inactive** slot:
1. Write DR(n)–DR(n+3) (the password).
2. Write the slot's CRC register.
3. Write DR11 with the pending bit set.
DR11 is a single 32-bit write, so switching slots is atomic. If power is lost part-way through steps 1–2, the new slot's CRC doesn't match and the old slot is still intact.
Write access needs `HAL_PWR_EnableBkUpAccess()` beforehand. Each write is `HAL_RTCEx_BKUPWrite()`.
## 4. Slot logic

| Event                                                                         | Action                                                                      |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| New password received (UART or SMS)                                           | Write it into the inactive slot, set pending, request a reconnect           |
| Choosing the password for QMTCONN                                             | Use the pending slot if one is set, otherwise the active slot               |
| CONNACK accepted with the pending slot                                        | Make it the active slot and clear pending                                   |
| CONNACK refused with ret_code 4 (bad username/password) or 5 (not authorised) | Use the **other** valid slot on the next attempt                            |
| Any other failure (timeout, network, QMTOPEN)                                 | Keep the same slot                                                          |
| No valid slot                                                                 | Bring up the network and SMS, but stop before QMTOPEN. Print `creds: NONE`. |

The rule "on an auth refusal, switch to the other slot" covers every case below:
- **First provisioning:** it works whether the broker is reloaded before or after the password is entered.
- **Rotation** (`provision rotate`, then the new password sent by SMS):
  - The new password is refused until the broker is redeployed, so the logger keeps using the old one.
  - After the redeploy, the old password is refused and the logger switches to the new one.
  - The new one is accepted and becomes the active slot.
- **A wrong or spoofed password:** the broker refuses it and the logger goes back to the working slot. Bad input can't brick a logger.

If both slots are refused, the logger keeps alternating between them under the existing backoff.
## 5. Bench ceremony (debug UART, 115200 8N1)

| # | Where | Action |
|---|---|---|
| 1 | Logger | Power on. The banner shows `Device ID: 4B010EA4  creds: NONE`. `CFG ID` prints it again. |
| 2 | Operator PC | `provision add 4B010EA4 --name "<name>" [--site …]`. This prints the login sheet. |
| 3 | Server | Regenerate passwd and reload the broker (a normal deploy). |
| 4 | Logger | `CFG PW <32 hex from the sheet>`. The logger replies `stored in slot B, ends …a3f1` and reconnects. |
| 5 | Logger | Wait for `MQTT Connected`. `CFG STATUS` must show `active=B (…a3f1)` and `last CONNACK: accepted`. |

Steps 3 and 4 can be done in either order. Step 5 is the acceptance check: a successful connection proves the right password is on the right logger.
### 5.1 CLI commands
`poll_debug_cli()` currently forwards anything that isn't `SMS` straight to the modem. The `CFG ` prefix must be checked before that forwarding happens.

| Command          | Action                                                                                                                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `CFG ID`         | Print the device ID, username and client ID                                                                                               |
| `CFG PW <32hex>` | Check it is exactly 32 hex characters (case-insensitive, stored lowercase). Store it as pending and request a reconnect.                  |
| `CFG STATUS`     | Show which slots are valid, which is active and which is pending, the last 4 characters of each, and the last CONNACK result and ret_code |
| `CFG CLEAR YES`  | Wipe both slots and the header. Plain `CFG CLEAR` only prints a warning.                                                                  |

- **Local echo:** while `CFG PW` is being typed, the CLI echoes `*` for each password character. Without this, terminal logs capture the password.
- **Output:** nothing ever prints the full password. Only the last 4 characters are shown, so they can be compared with the sheet.
## 6. Changing the password by SMS
- **Format:** `PW <32hex>`. The keyword is matched case-insensitively and the hex is lowercased before it is checked.
  - The current test handler uppercases the whole message. The new parser must not do that to the password.
- **Who can send it:** only whitelisted sender numbers (compiled in for now). Anything else is ignored and logged.
- **What it does:** calls the same "store as pending, then reconnect" function as `CFG PW`.
- **Replies:**
  - `PW OK …a3f1` once the password is stored.
  - Optionally `PW ACTIVE …a3f1` once the broker accepts it.
- **Debug log:** the `INCOMING SMS` print must mask the password.
- **Recovery:** accepting an SMS must **not** depend on the stored password. If VBAT is lost, the slots are empty, and SMS is how the logger is recovered without a site visit.
## 7. Changes to existing code

| Where | Change |
|---|---|
| New `App/common/{Inc,Src}/creds_store.{h,c}` | Register map, slots, CRC. API: `creds_load()`, `creds_set_pending(hex)`, `creds_current(out)`, `creds_report(result)`, `creds_status(out)`, `creds_clear()` |
| `ec200_driver.c`, `EC200_MTOpen_Wait` | `conn_cmd[64]` is too small. `AT+QMTCONN=0,"LOG_XXXXXXXX","XXXXXXXX","<32hex>"\r\n` is about 75 characters, so `snprintf` would cut off the password. Change it to 96 and send the username and password. |
| `ec200_driver.c/.h` | Add `ec200_set_credentials(dev, user, pw)` |
| `ec200_driver.c/.h` | Add `ec200_request_reconnect(dev)`. It calls `start_reconnect()` when online or connecting, and cuts short the wait when in Backoff. |
| `ec200_driver.c/.h` | Report the CONNACK outcome (accepted, auth-refused (4/5) or other) to the app, so `creds_report()` can switch slots. Keep the credential logic out of the driver. |
| `ec200_driver.c` | When there are no credentials, hold before QMTOPEN |
| `app_main.c`, `poll_debug_cli()` | `CFG` commands and `*` echo |
| `app_main.c`, SMS handler | Single call: `creds_set_pending()`, then `ec200_request_reconnect()` |
| `app_main.c`, boot banner | Print the device ID and credential status |

## 8. Ways the backup registers can be lost

| Risk                       | Effect                                                                                                                                                                            | What to do                                                                                              |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| VBAT cell dead or missing  | Both slots wiped. The logger shows `creds: NONE` and holds before QMTOPEN.                                                                                                        | Recover with `provision sheet <id>` plus SMS or UART. **Check that VBAT is wired on the board.**        |
| RTC clock source change    | `HAL_RCCEx_PeriphCLKConfig` resets the whole backup domain if RTCSEL differs from the current source. A firmware update that moves the RTC off LSE wipes every logger's password. | Never change the RTC clock source in a firmware update. Put a comment next to the RTC config saying so. |
| Tamper detection           | A tamper event erases the backup registers. Tamper is off today.                                                                                                                  | Revisit this if tamper is ever enabled.                                                                 |
| Reflash or full chip erase | No effect                                                                                                                                                                         | –                                                                                                       |

## 9. Security notes and open items
- **TLS is off** (`AT+QMTCFG="ssl",0,0`). The username and password cross the network in plaintext.
  - Enabling TLS with server certificate verification (`AT+QSSLCFG`, CA certificate uploaded to the modem) is the next big step.
  - SMS is plaintext over the carrier too.
- **Debug UART access:** anyone with physical access to the debug UART can set credentials. This is accepted for now.
- **Flash read protection:** not needed for this design, because the password is not in flash. Consider RDP Level 1 later for the firmware itself.
- **Device ID collisions:** the ID is only 32 bits. `provision add` refuses duplicates, so a collision shows up when the logger is provisioned.
- **Open:**
  - Confirm a VBAT cell on the production board.
  - Decide the SMS sender whitelist.
  - Decide whether `PW ACTIVE` is sent as a confirmation SMS.
