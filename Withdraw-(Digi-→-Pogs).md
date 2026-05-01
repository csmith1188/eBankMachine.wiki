# 📤 Withdraw Flow (Digi → Pogs)

The withdraw flow lets a user spend **digipogs** and receive physical **pogs** from the machine.

The machine first charges the user through the Formbar API. Only after the API transfer succeeds does the servo start dropping physical pogs.

---

## 🧠 Simple Summary

```mermaid
flowchart TD
    A[User selects Withdraw] --> B[Enter From ID or scan NFC]
    B --> C[Validate ID with Formbar API]
    C -->|Valid| D[Confirm user]
    C -->|Invalid| E[Show error and retry]
    D --> F[Enter PIN or scan NFC]
    F --> G[Enter number of pogs]
    G --> H[Confirm withdrawal]
    H --> I[Send API transfer]
    I -->|Success| J[Start physical dropper]
    I -->|Fail| K[Show error and return to menu]
    J --> L[Drop IR counts pogs]
    L --> M[Stop when target reached]
    M --> N[Return to menu]
```

---

## 🎛️ Starting Withdraw Mode

From the main menu:

| Key | Action |
|---|---|
| `A` | Start Withdraw mode |

Withdraw mode starts by resetting the withdraw wizard values:

- sender ID
- PIN
- pog amount
- withdraw state

The LCD shows:

```txt
Enter FROM ID
Enter:
```

---

## 🔢 Step 1 — Enter FROM ID

The user enters the ID of the account that will pay digipogs.

The ID can be entered in two ways:

<table>
<tr>
<td width="50%">

### 🔢 Keypad

Type the user ID manually.

Then press:

```txt
#
```

</td>
<td width="50%">

### 📡 NFC Card

Scan an NFC card while on the FROM ID entry screen.

The machine loads the card ID into the entry field.

</td>
</tr>
</table>

---

## ✅ Step 2 — Validate ID

After the user presses `#`, the ESP32 checks if the ID exists using the Formbar user lookup API.

If WiFi is missing, the LCD shows:

```txt
No WiFi
Try again
```

If the ID does not exist, the LCD shows:

```txt
ID Not Found
Try again
```

If the lookup fails for another reason, the LCD shows:

```txt
Bad ID/WiFi
Try again
```

If the ID is valid, the machine moves to the confirmation screen.

---

## 👤 Step 3 — Confirm User

The machine shows the ID and username if available.

Example:

```txt
ID 123 Name
*=No  #=Yes
```

| Key | Action |
|---|---|
| `#` | Confirm user and continue to PIN |
| `*` | Go back to FROM ID entry |

This helps prevent the user from withdrawing from the wrong account.

---

## 🔐 Step 4 — Enter PIN

After the FROM ID is confirmed, the user enters their PIN.

LCD:

```txt
Enter PIN
Enter:
```

The PIN can be entered in two ways:

<table>
<tr>
<td width="50%">

### 🔢 Keypad

Type the PIN manually.

The LCD masks the digits as:

```txt
****
```

</td>
<td width="50%">

### 📡 NFC Card

Scan the same user card while on the PIN entry screen.

The machine decrypts and loads the card PIN.

</td>
</tr>
</table>

Press `#` to continue.

If the PIN value is invalid or empty, the LCD shows:

```txt
Invalid PIN
```

---

## 🪙 Step 5 — Enter Pogs Amount

The user enters how many physical pogs they want.

LCD:

```txt
Enter POGS
Enter:
```

After typing the amount, press:

```txt
#
```

If the amount is invalid, the LCD shows:

```txt
Invalid POGS
```

---

## ⚠️ Low Stock Warning

Before final confirmation, the machine checks estimated inventory.

If the requested amount is greater than the current estimated pog count, the LCD warns the user.

Example:

```txt
Low Stock Warn
3 left, want 5
```

This is a warning, not a hard stop.

The machine still allows the user to continue.

---

## ✅ Step 6 — Confirm Withdrawal

The machine calculates the digipog cost.

Current withdraw conversion rate:

| Physical | Digital |
|---|---:|
| 1 pog | 110 digipogs |

Formula:

```txt
digipogs = pogs × 110
```

Example confirmation:

```txt
Use 330 dpogs?
*=No   #=Yes
```

| Key | Action |
|---|---|
| `#` | Confirm and send transfer |
| `*` | Cancel and return to menu |

---

## 🌐 Step 7 — API Transfer

When the user confirms, the ESP32 sends a Formbar transfer request.

| Field | Value |
|---|---|
| From | User ID |
| To | Kiosk account |
| Amount | Pogs × 110 |
| Reason | `Digi -> Pogs` |
| PIN | User PIN |

The machine shows:

```txt
Transferring...
Please wait
```

---

## 🎉 Transfer Success

If the API transfer succeeds:

```txt
Transfer OK
Dropping...
```

Then the machine starts the physical dropper.

Important rule:

> The machine should only start dropping pogs after the API transfer succeeds.

---

## ❌ Transfer Failure

If the API transfer fails:

```txt
Transfer FAIL
<reason>
```

The machine does **not** start the dropper.

Possible causes:

- invalid PIN
- account has no PIN set
- not enough balance
- same-account transfer issue
- WiFi issue
- API/server issue
- bad JSON response

The OTA debug log usually contains the full API response.

---

## ⚙️ Step 8 — Physical Drop

The physical drop is started with:

```cpp
startDrop(pogs);
```

The dropper system:

1. Attaches the servo
2. Moves servo to the down/drop position
3. Starts counting with the drop IR sensor
4. Updates LCD count
5. Stops when target amount is reached

LCD example:

```txt
Dropping: 3
Done: 0/3
```

---

## 👁️ Drop IR Counting

The drop sensor watches for pogs passing through the chute.

The sensor is connected to:

```txt
GPIO 34
```

Counting behavior:

- waits briefly after drop starts
- reads the analog drop sensor
- compares value against the drop threshold
- counts rising threshold crossings
- uses cooldown to avoid double-counting

Current drop cooldown:

```txt
500 ms
```

---

## ✅ Drop Complete

When the machine detects the target number of pogs, it:

1. Stops the servo
2. Updates estimated inventory
3. Shows dropped count
4. Clears drop state
5. Returns to main menu

Example:

```txt
Dropped (3)
pogs
```

---

## 🛑 Limit Switch / Jam Handling

If the limit switch triggers during a real withdraw drop, the machine treats it as a jam or limit event.

The machine:

1. Stops the servo
2. Stops current motion
3. Calculates how many pogs were not dropped
4. Converts remaining pogs back into digipogs
5. Creates a pending refund
6. Runs an unjam/recovery movement
7. Tries to send the refund
8. Returns to the main menu

---

## 🔄 Refund Calculation

If the machine charges for more pogs than it successfully drops, it calculates:

```txt
remaining pogs = target drops - dropped count
refund digipogs = remaining pogs × 110
```

Example:

| Target | Dropped | Remaining | Refund |
|---:|---:|---:|---:|
| 5 | 3 | 2 | 220 digipogs |

Refunds are only allowed during real withdraws.

Debug drops do **not** create refunds.

---

## 🧰 Manual Unjam Shortcut

During withdraw mode, pressing `D` three times triggers a short unjam movement.

| Input | Action |
|---|---|
| `D` × 3 | Servo up for 2 seconds |

This is only allowed when the machine is not already moving.

---

## 🔙 Cancel Behavior

### While entering FROM ID, PIN, or POGS

| Situation | Press `*` |
|---|---|
| Entry is empty | Return to main menu |
| Entry has digits | Clear entry |

### While confirming FROM ID

| Press | Action |
|---|---|
| `*` | Go back to FROM ID entry |
| `#` | Continue to PIN |

### While confirming final withdraw

| Press | Action |
|---|---|
| `*` | Cancel and return to main menu |
| `#` | Send API transfer |

---

## 📡 NFC During Withdraw

NFC is allowed only during safe entry screens:

| Withdraw Screen | NFC Action |
|---|---|
| FROM ID entry | Loads card ID |
| PIN entry | Loads decrypted card PIN |
| POGS entry | NFC disabled |
| Confirm screen | NFC disabled |
| Dropping | NFC disabled |

This prevents NFC polling from interfering with timing-sensitive drop detection.

---

## 🧪 Debugging Withdraw

Use the OTA debug page for testing.

| Tool | Use |
|---|---|
| Drop 1 | Test one physical drop |
| Drop All | Timing/debug drop test |
| IR Live | Watch drop sensor values |
| IR Scan 10s | Log sensor min/avg/max |
| Servo Up/Down | Test servo direction |
| Limit Live | Test jam switch |
| NFC ID Scan | Test NFC card ID read |
| Debug Log | View transfer and drop errors |

---

## ⚠️ Common Problems

### Transfer fails

Possible causes:

- invalid PIN
- user has no PIN set
- not enough digipogs
- API rejected request
- WiFi disconnected
- kiosk/user ID issue

Check the debug OTA log for the exact API response.

---

### Dropper does not start

Possible causes:

- API transfer failed
- machine is busy
- limit switch is pressed
- servo power issue
- `motionState` is not idle

The dropper should not start unless the digital transfer succeeds.

---

### Pogs drop but are not counted

Possible causes:

- drop IR sensor misaligned
- threshold too high
- sensor plugged into wrong pin
- pog does not cross beam
- cooldown too long
- analog value never crosses threshold

Use **IR Live** and manually block the drop sensor to check the raw value.

---

### Pogs count twice

Possible causes:

- pog bouncing near sensor
- reflections
- cooldown too short
- sensor noise
- bad alignment

Current drop cooldown is **500 ms**.

---

### Refund does not send

Possible causes:

- WiFi failed during refund
- API rejected refund
- kiosk account PIN issue
- refund was blocked because it was a debug/manual drop

Pending refunds retry automatically.

---

## ✅ Withdraw Checklist

Before testing real withdrawals:

- [ ] Main menu starts correctly
- [ ] `A` enters withdraw mode
- [ ] Keypad can enter FROM ID
- [ ] NFC can fill FROM ID
- [ ] ID validation works
- [ ] Confirm screen shows correct user
- [ ] PIN entry masks digits
- [ ] NFC can fill PIN
- [ ] POGS amount entry works
- [ ] Final confirmation shows correct digipog cost
- [ ] API transfer succeeds before drop starts
- [ ] Servo moves in the correct direction
- [ ] Drop IR sensor counts each pog
- [ ] Machine stops after target amount
- [ ] Inventory decreases
- [ ] Limit switch stops motion
- [ ] Refund is created only for real withdraw failures
- [ ] Machine returns to main menu

---

## 🧾 Code References

| File | Purpose |
|---|---|
| `withdraw.cpp` | Main withdraw wizard and API transfer |
| `drop.cpp` | Physical dropper and drop IR counting |
| `hardware.cpp` | Servo helpers, limit switch, IR calibration |
| `nfc_auth.cpp` | NFC ID/PIN fill during withdraw |
| `formbar.cpp` | API transfer logic |
| `refund_tick.cpp` | Pending refund retry system |
| `config.cpp` | Withdraw rate, timing, servo values |