# 🧪 Debug & OTA

The eBank Machine includes a web-based debug and OTA system hosted directly by the ESP32.

The debug site is used to:

- upload new firmware
- view live machine status
- read debug logs
- test hardware
- control the servo/dropper
- run IR, NFC, keypad, and I2C checks

---

## 🧠 Simple Summary

```mermaid
flowchart TD
    A["ESP32 WiFi Connected"] --> B["Web Server Starts"]
    B --> C["OTA Upload Page"]
    B --> D["Debug Dashboard"]

    D --> E["Live Status Badges"]
    D --> F["Live Log"]
    D --> G["Machine Controls"]
    D --> H["Testing Mode Controls"]

    G --> I["Drop 1"]
    G --> J["Drop All"]
    G --> K["Servo Up"]
    G --> L["IR Scan"]
    G --> M["NFC ID Scan"]

    H --> N["Keypad Live"]
    H --> O["IR Live"]
    H --> P["Limit Live"]
    H --> Q["I2C Scan"]
```

---

## 🌐 Accessing the Web Interface

The ESP32 hosts a web server after WiFi connects.

The debug log prints the IP address when the server starts.

Example:

```txt
HTTP: http://192.168.x.x/
Debug: http://192.168.x.x/debug
```

You can also use the configured OTA hostname if mDNS works.

Example:

```txt
http://digipog-kiosk.local/debug
```

If mDNS does not work, use the IP address.

---

## 🔑 Login Page

The root page is:

```txt
/
```

It shows a simple login page.

After login, it opens:

```txt
/serverIndex
```

This page contains the OTA upload form and a link to the debug page.

---

## ⬆️ OTA Firmware Upload

OTA updates happen from:

```txt
/serverIndex
```

The upload page includes:

- OTA password field
- firmware file picker
- update button
- upload progress display

The update endpoint is:

```txt
/update
```

After a successful update, the ESP32 reboots.

---

## 🔐 OTA Password

The OTA upload requires the configured OTA password.

If the password is wrong:

- upload is denied
- update is aborted
- debug log records the failed attempt

The OTA password is stored in firmware configuration.

---

## 🧭 Main Debug Page

The main debug dashboard is:

```txt
/debug
```

This page includes:

- sticky top control panel
- machine status badges
- machine control buttons
- testing mode buttons
- live scrolling debug log
- auto-stick-to-bottom toggle

---

## 🏷️ Status Badges

The debug page shows live status badges from:

```txt
/debug/status
```

The JSON status includes:

| Field | Meaning |
|---|---|
| `mode` | Current machine mode |
| `motion` | Dropper motion state |
| `testActive` | Whether testing mode is active |
| `testView` | Current test view |
| `inventory` | Estimated pog inventory |
| `capacity` | Max pog capacity |
| `lowStock` | Whether inventory is low |
| `limitPressed` | Limit switch state |
| `wifi` | WiFi connection status |
| `refundPending` | Whether a refund is waiting |

---

## 📜 Live Debug Log

The debug log is displayed from:

```txt
/debug.txt
```

The page refreshes the log automatically.

The log includes:

- API transfer results
- ID lookup results
- NFC events
- IR sensor events
- drop counts
- refund events
- testing events
- WiFi/debug server messages

---

## 🧹 Clear Log

Button:

```txt
Clear Log
```

Route:

```txt
/debug/clear
```

This clears the in-memory debug buffer.

It does not reboot the ESP32.

---

## 🔁 Reboot

Button:

```txt
Reboot
```

Route:

```txt
/reboot
```

This restarts the ESP32.

Use this after:

- bad hardware state
- WiFi issues
- major firmware test
- OTA update confirmation

---

## 🕹️ Machine Controls

The debug page includes direct machine control buttons.

| Button | Route | Purpose |
|---|---|---|
| Clear Log | `/debug/clear` | Clear debug text |
| Servo Up 10s | `/debug/up10` | Run servo upward for recovery |
| Drop 1 | `/debug/drop1` | Test one physical drop |
| Reset Inventory | `/debug/resetinventory` | Reset pog count estimate |
| Drop All | `/debug/dropall` | Timed/debug full drop test |
| IR Scan 10s | `/debug/irscan10` | Log IR raw readings |
| NFC ID 10s | `/debug/nfcid10` | Scan for card ID |
| Reboot | `/reboot` | Restart ESP32 |

---

## ⚙️ Servo Up 10s

Button:

```txt
Servo Up 10s
```

Route:

```txt
/debug/up10
```

This runs the servo in the recovery/up direction for 10 seconds.

Use it for:

- unjamming
- testing servo direction
- clearing the mechanism

The machine rejects this command if it is busy.

---

## 🪙 Drop 1

Button:

```txt
Drop 1
```

Route:

```txt
/debug/drop1
```

This starts a one-pog debug drop.

Use it to test:

- servo movement
- drop chute
- drop IR detection
- basic physical count behavior

Debug drops should not create refunds.

---

## 🪙 Drop All

Button:

```txt
Drop All
```

Route:

```txt
/debug/dropall
```

This starts a large debug drop target and enables drop timing.

Use it to measure:

- drop spacing
- average drop interval
- mechanical consistency
- sensor count behavior

Debug drop-all mode should not create refunds.

---

## 🔢 Reset Inventory

Button:

```txt
Reset Inventory
```

Route:

```txt
/debug/resetinventory
```

This resets estimated inventory to the configured max capacity.

Use after:

- refilling pogs
- clearing a jam
- manual testing
- wrong inventory estimate

---

## 👁️ IR Scan 10s

Button:

```txt
IR Scan 10s
```

Route:

```txt
/debug/irscan10
```

This runs a 10-second IR sensor scan.

It logs:

- raw drop sensor values
- raw deposit sensor values
- min value
- average value
- max value
- current thresholds

Use this to tune or diagnose IR sensor problems.

---

## 📡 NFC ID 10s

Button:

```txt
NFC ID 10s
```

Route:

```txt
/debug/nfcid10
```

This scans for an NFC card for up to 10 seconds.

If a valid card ID is found, it displays the ID on the LCD and logs it.

If a card is present but no ID is readable, the debug log records that the tag was detected but no valid ID was found.

---

## 🧪 Testing Mode

Testing mode is a special machine mode for hardware checks.

It can be entered from:

```txt
/test/enter
```

And exited from:

```txt
/test/exit
```

When testing mode is active:

```cpp
tradeMode = MODE_TESTING
```

Testing mode should not perform real transactions.

---

## 🧪 Testing Controls

| Button | Route | Purpose |
|---|---|---|
| Enter Test | `/test/enter` | Enter testing mode |
| Exit Test | `/test/exit` | Return to main menu |
| I2C Scan | `/test/i2cscan` | Scan I2C bus |
| Keypad Live | `/test/keypad` | Watch keypad input |
| IR Live | `/test/ir` | Watch IR sensor values |
| Limit Live | `/test/limit` | Watch limit switch |
| Servo Up 2s | `/test/servo/up2` | Short servo up test |
| Servo Down 2s | `/test/servo/down2` | Short servo down test |

---

## 🔎 I2C Scan

Button:

```txt
I2C Scan
```

Route:

```txt
/test/i2cscan
```

This scans I2C addresses from 1 to 126.

Use it to confirm:

- LCD is detected
- PN532 is detected
- I2C wiring is correct
- SDA/SCL are not swapped
- a device is not missing from the bus

Results appear in the debug log.

---

## 🔢 Keypad Live

Button:

```txt
Keypad Live
```

Route:

```txt
/test/keypad
```

This shows the last keypad key detected.

Use it to diagnose:

- wrong key mapping
- ghosting
- row/column wiring issues
- debounce problems
- keys firing incorrectly

This is useful for problems like pressing `4` and sometimes getting `1`.

---

## 👁️ IR Live

Button:

```txt
IR Live
```

Route:

```txt
/test/ir
```

This shows live drop and deposit IR raw values.

Use it to compare raw readings against trigger thresholds.

Good test:

1. Watch idle value
2. Block drop IR sensor
3. Block deposit IR sensor
4. Confirm each value changes clearly
5. Confirm values cross threshold when blocked

---

## 🛑 Limit Live

Button:

```txt
Limit Live
```

Route:

```txt
/test/limit
```

This shows whether the limit switch is pressed or released.

Use it to check:

- switch wiring
- active-low behavior
- stuck switch
- jam detection input

---

## ⚙️ Servo Up/Down 2s

Buttons:

```txt
Servo Up 2s
Servo Down 2s
```

Routes:

```txt
/test/servo/up2
/test/servo/down2
```

These run short servo tests.

Use them to confirm:

- servo direction
- pulse values
- power stability
- mechanical motion

If the ESP32 resets during this test, the servo power is probably unstable.

---

## 🚦 Busy Protection

Many debug actions are blocked if the machine is busy.

A command may return:

```txt
busy
```

This prevents unsafe actions while the machine is:

- dropping
- in a real transaction flow
- moving the servo
- processing another hardware action

---

## 🔄 Auto-Updating Page

The debug page updates using JavaScript.

It repeatedly fetches:

```txt
/debug.txt
/debug/status
```

The log panel scrolls inside its own box instead of forcing the whole page to jump.

There is also an auto-stick toggle:

```txt
Auto-stick to bottom
```

Turn this off if you want to scroll up and read older logs without being pulled back down.

---

## 🧰 Debug Buffer

Debug messages are stored in a fixed-size buffer.

Messages are added with:

```cpp
dbgPrintf()
```

If the buffer fills, old text is dropped so the newest debug messages remain available.

This avoids using too much ESP32 memory.

---

## ⚠️ Debug Safety Rules

Debug mode must follow these rules:

| Rule | Reason |
|---|---|
| Debug drops should not create refunds | Prevents fake refunds |
| Servo tests should not run while busy | Prevents mechanism conflicts |
| Drop tests should check limit switch | Prevents jams/damage |
| Testing mode should not send transfers | Prevents accidental transactions |
| OTA upload should stop servo first | Avoids hardware motion during update |

---

## 🧯 Troubleshooting With Debug Page

### Machine not responding

Check:

- WiFi badge
- current mode badge
- debug log
- whether motion says `DROPPING`
- whether limit switch says `PRESSED`

---

### LCD works but web page does not

Possible causes:

- WiFi not connected
- wrong IP address
- mDNS not working
- ESP32 web server not started
- device is rebooting repeatedly

---

### OTA upload fails

Possible causes:

- wrong OTA password
- bad firmware file
- WiFi dropped during upload
- ESP32 ran out of memory
- upload interrupted

---

### IR sensor issue

Use:

- IR Live
- IR Scan 10s
- Debug Log

Check whether the raw value crosses the threshold clearly.

---

### Keypad issue

Use:

- Keypad Live
- Debug Log

Check whether a single key press creates the expected key.

---

### NFC issue

Use:

- I2C Scan
- NFC ID 10s
- Debug Log

If I2C scan does not detect the PN532, check wiring first.

---

## ✅ Debug & OTA Checklist

Before relying on the debug page:

- [ ] ESP32 connects to WiFi
- [ ] IP address appears in debug/serial log
- [ ] `/debug` loads in browser
- [ ] status badges update
- [ ] live log updates
- [ ] Clear Log works
- [ ] I2C Scan works
- [ ] Keypad Live shows key presses
- [ ] IR Live changes when sensors are blocked
- [ ] Limit Live changes when switch is pressed
- [ ] Servo Up/Down moves correctly
- [ ] Drop 1 works without refund
- [ ] NFC ID 10s can read a card
- [ ] OTA upload accepts correct password
- [ ] ESP32 reboots after OTA update

---

---

## 🔓 Debug Page Protection Warning

The `/debug` page currently has **no real authentication protection**.

The root page (`/`) has a simple login screen, but the debug dashboard itself can be opened directly if someone knows the URL:

```txt
/debug
```

That means anyone on the same network who finds the ESP32 IP address could potentially access the debug controls.

This matters because `/debug` can control real hardware actions, including:

- clearing logs
- moving the servo
- dropping pogs
- resetting inventory
- running IR scans
- scanning NFC cards
- rebooting the ESP32

---

## ⚠️ Current Security Risk

The debug page should be treated as a trusted-network-only tool.

Current risk:

| Risk | Impact |
|---|---|
| No `/debug` login check | Anyone on the same network may open it |
| Servo controls exposed | Someone could move the mechanism |
| Drop controls exposed | Someone could trigger test drops |
| Reboot exposed | Someone could restart the machine |
| Debug logs exposed | Someone could view machine/API behavior |

The OTA upload still requires the OTA password, but the debug controls themselves are not protected.

---

## 🔒 Recommended Fix Later

A future version should add protection to `/debug` and debug POST routes.

Recommended options:

| Option | Notes |
|---|---|
| Basic HTTP auth | Simple username/password gate for debug pages |
| Shared debug password | Require password before showing controls |
| Route-level auth check | Protect every `/debug/*` and `/test/*` route |
| Disable debug in production | Compile-time or config flag |
| Local-only access | Only allow debug from trusted network/IP |

At minimum, every route that can move hardware or reboot the ESP32 should require authentication.

Protected routes should include:

```txt
/debug
/debug/clear
/debug/up10
/debug/drop1
/debug/resetinventory
/debug/dropall
/debug/irscan10
/debug/nfcid10
/reboot
/test/enter
/test/exit
/test/i2cscan
/test/keypad
/test/ir
/test/limit
/test/servo/up2
/test/servo/down2
```

Until this is fixed, only connect the machine to a trusted WiFi network.
---

## 🧾 Code References

| File | Purpose |
|---|---|
| `ota_web.cpp` | OTA upload page, debug dashboard, debug routes |
| `testing.cpp` | Testing mode, I2C scan, live keypad/IR/limit views |
| `globals.cpp` | Debug buffer, web server object, shared status |
| `net.cpp` | WiFi reconnect and web setup startup |
| `hardware.cpp` | Servo helpers, IR calibration, limit switch |
| `drop.cpp` | Debug drop behavior and drop timing |
| `ntag.cpp` | NFC ID/card reading from debug tools |
| `config.cpp` | OTA hostname, OTA password, timing values |