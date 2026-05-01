
This page tracks the most important improvements, fixes, and upgrades for the eBank Machine.

Use it as a development roadmap.

---

## 🚦 Priority Summary

| Priority | Area | Why It Matters |
|---|---|---|
| High | Debug security | `/debug` currently has no real protection |
| High | IR reliability | Deposit/drop counting must be accurate |
| High | Keypad reliability | Wrong key input can break transactions |
| High | API error display | LCD should show useful failure reasons |
| Medium | NFC reliability | Card login/write should be dependable |
| Medium | Inventory tracking | Physical pog count estimate can drift |
| Medium | Documentation | Wiki should stay synced with firmware |
| Low | UI polish | Better LCD/debug wording improves usability |

---

## 🔴 High Priority

<table>
<tr>
<td width="50%">

### 🔐 Protect `/debug`

The debug page currently has no real authentication protection.

Anyone on the same network who knows the ESP32 IP address can open:

```txt
/debug
```

Recommended fix:

- add auth to `/debug`
- add auth to every `/debug/*` POST route
- add auth to every `/test/*` route
- protect `/reboot`
- keep OTA password protection

</td>
<td width="50%">

### 👁️ Improve IR Reliability

The IR sensors are critical for both deposit and withdraw.

Recommended work:

- test raw values with real pogs
- compare idle vs blocked readings
- tune thresholds
- test different lighting conditions
- confirm deposit beam timing window
- confirm drop cooldown timing

</td>
</tr>

<tr>
<td>

### 🔢 Fix Keypad Ghosting

The keypad has had issues where `4` sometimes reads as `1` or `4`.

Recommended work:

- re-check row/column wiring
- test with Keypad Live
- inspect keypad connector
- test another keypad if available
- consider stronger debounce/lockout
- confirm no pin conflict/noise

</td>
<td>

### ❌ Improve API Error LCD Messages

The debug log shows exact API failure messages, but the LCD should show short useful versions.

Recommended LCD messages:

- `Invalid PIN`
- `PIN not setup`
- `Same account`
- `No balance`
- `Network issue`
- `Bad reply`

</td>
</tr>
</table>

---

## 🟠 Medium Priority

<table>
<tr>
<td width="50%">

### 📡 Improve NFC Reliability

NFC is useful, but it needs to be predictable.

Recommended work:

- test card reading from every allowed screen
- test encrypted PIN loading
- test card write + verify repeatedly
- test card removal detection
- check antenna placement
- avoid metal near PN532 antenna

</td>
<td width="50%">

### 🧾 Improve Inventory Tracking

The current inventory count is an estimate.

Recommended work:

- reset inventory after refill
- document refill process
- maybe add a web refill button with count input
- display low-stock warnings clearly
- avoid inventory going negative
- test failed-drop inventory behavior

</td>
</tr>

<tr>
<td>

### 🧪 Expand Debug Tools

The debug page is already useful, but it can do more.

Possible additions:

- live thresholds shown beside IR raw values
- recent key press history
- NFC UID display
- API response display panel
- separate debug tabs
- safer confirmation prompts for drop/reboot

</td>
<td>

### 🛠️ Improve Mechanical Recovery

Limit switch recovery currently runs a long unjam movement.

Recommended work:

- test jam scenarios safely
- reduce or tune recovery time if needed
- confirm refund behavior
- log more recovery details
- add manual recovery instructions to wiki

</td>
</tr>
</table>

---

## 🟡 Low Priority

<table>
<tr>
<td width="50%">

### 📺 Improve LCD Wording

LCD messages only have 16 characters per line, so wording needs to stay short.

Possible improvements:

- clearer transfer failure messages
- clearer NFC write messages
- better low-stock warning
- consistent success/failure language

</td>
<td width="50%">

### 🎨 Polish Debug UI

The debug page is functional, but could be cleaner.

Possible improvements:

- sections/tabs
- better mobile layout
- safer button colors
- confirmation popups
- status cards for sensors
- separate transaction/error panel

</td>
</tr>

<tr>
<td>

### 📘 Keep Wiki Updated

The wiki should match the firmware.

Update docs when changing:

- pins
- modes
- routes
- sensor timings
- conversion rates
- NFC card format
- API behavior

</td>
<td>

### 🧼 Clean Old Code

Some older/stub code still exists.

Cleanup targets:

- old card update stub
- unused states
- duplicated helper functions
- stale comments
- old plain-card helpers if no longer needed

</td>
</tr>
</table>

---

## 🧪 Testing Plan

Before calling the machine “stable,” run these tests.

---

### 1. Boot Test

| Check | Expected Result |
|---|---|
| ESP32 powers on | No reset loop |
| LCD initializes | Boot message appears |
| IR calibration runs | Thresholds logged |
| Main menu appears | Machine ready |
| WiFi connects | Debug page available |

---

### 2. Keypad Test

Use:

```txt
/debug → Keypad Live
```

Test every key:

| Key | Expected |
|---|---|
| `0–9` | Correct digit appears |
| `A` | Correct A input |
| `B` | Correct B input |
| `C` | Correct C input |
| `D` | Correct D input |
| `*` | Correct cancel input |
| `#` | Correct confirm input |

Special focus:

- press `4` repeatedly
- hold `4`
- press nearby keys
- confirm it does not appear as `1`

---

### 3. IR Sensor Test

Use:

```txt
/debug → IR Live
/debug → IR Scan 10s
```

Check:

- idle raw values
- blocked raw values
- drop sensor response
- deposit sensor response
- threshold crossing
- sensor stability
- ambient light effects

---

### 4. NFC Test

Test:

| Test | Expected Result |
|---|---|
| NFC ID 10s | Reads valid card ID |
| NFC write | Writes ID + encrypted PIN |
| Verify write | Shows `WRITE OK` |
| Withdraw ID scan | Fills FROM ID |
| Withdraw PIN scan | Fills PIN |
| Deposit scan | Fills destination ID |
| Transfer sender scan | Fills FROM ID |
| Transfer receiver scan | Fills TO ID |

---

### 5. Deposit Test

Run a small deposit:

| Step | Expected |
|---|---|
| Press `B` | Deposit starts |
| Enter/scan ID | ID fills correctly |
| Confirm ID | Scanning starts |
| Insert pog | Count increases |
| Press `#` | Transfer sends |
| Success | LCD shows deposited amount |

Also test:

- cancel during ID entry
- cancel during scanning
- tamper detection
- failed WiFi/API response

---

### 6. Withdraw Test

Run a small withdraw:

| Step | Expected |
|---|---|
| Press `A` | Withdraw starts |
| Enter/scan ID | ID fills correctly |
| Confirm ID | PIN screen appears |
| Enter/scan PIN | PIN fills correctly |
| Enter pog count | Confirmation appears |
| Confirm | API transfer sends |
| Success | Dropper starts |
| Drop IR sees pog | Count increases |
| Target reached | Servo stops |

Also test:

- invalid PIN
- no balance
- low stock warning
- limit switch during drop
- refund behavior

---

### 7. Student Transfer Test

Run a small transfer:

| Step | Expected |
|---|---|
| Press `C` | Transfer starts |
| Enter sender ID | Sender validates |
| Enter PIN | PIN accepted by API |
| Enter receiver ID | Receiver validates |
| Enter amount | Confirmation appears |
| Confirm | Main transfer sends |
| Tax transfer sends | LCD shows tax + total |

Also test:

- invalid sender
- invalid receiver
- invalid PIN
- same-account transfer
- not enough balance

---

### 8. Debug Security Test

Before using outside a trusted room/network:

| Check | Expected |
|---|---|
| Open `/debug` directly | Should require auth after fix |
| Press hardware controls | Should require auth after fix |
| Open `/test/*` routes | Should require auth after fix |
| Open `/reboot` | Should require auth after fix |
| OTA upload wrong password | Should fail |

Right now `/debug` is not protected, so this is a major fix.

---

## 🛡️ Security Roadmap

Recommended order:

1. Add auth check helper
2. Protect `/debug`
3. Protect `/debug/*` POST routes
4. Protect `/test/*` POST routes
5. Protect `/reboot`
6. Add warning banner when debug auth is disabled
7. Consider disabling debug controls in production

---

## 🧰 Code Cleanup Roadmap

Recommended cleanup:

| Area | Work |
|---|---|
| API errors | Parse API response into LCD-safe messages |
| NFC helpers | Remove old helpers only after confirming compatibility |
| Testing mode | Keep keypad/IR/limit live behavior consistent |
| Config | Move tunable values into clearly labeled sections |
| UI | Make all LCD messages fit 16x2 |
| Debug routes | Add route auth and safer confirmations |

---

## 📘 Documentation Roadmap

Recommended remaining wiki pages:

| Page | Purpose |
|---|---|
| API Integration | Formbar endpoints, payloads, responses |
| Error Handling & Recovery | Refunds, jams, failed transfers |
| Troubleshooting | Real-world failure fixes |
| Configuration | Rates, pins, WiFi, timing values |
| Changelog | Track major code/hardware changes |

---

## ✅ Short-Term To-Do List

Use this as the current working list:

- [ ] Add protection to `/debug`
- [ ] Add protection to `/debug/*`
- [ ] Add protection to `/test/*`
- [ ] Protect `/reboot`
- [ ] Verify keypad ghosting fix
- [ ] Run IR Live with real pogs
- [ ] Tune deposit beam timing if needed
- [ ] Test Drop 1 repeatedly
- [ ] Test NFC write and verify
- [ ] Test invalid PIN LCD message
- [ ] Test same-account transfer error
- [ ] Test refund after limit switch
- [ ] Add API Integration wiki page
- [ ] Add Troubleshooting wiki page
- [ ] Add Changelog wiki page