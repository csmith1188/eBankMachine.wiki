# 📥 Deposit Flow (Pogs → Digi)

The deposit flow lets a user insert physical **pogs** into the machine and receive **digipogs** through the Formbar API.

The machine counts physical pogs using the **deposit IR sensor**, then sends a digital transfer from the kiosk account to the selected user.

---

## 🧠 Simple Summary

```mermaid
flowchart TD
    A[User selects Deposit] --> B[Enter ID or scan NFC]
    B --> C[Validate ID with Formbar API]
    C -->|Valid| D[Confirm user]
    C -->|Invalid| E[Show error and retry]
    D --> F[Insert pogs]
    F --> G[IR sensor counts valid pogs]
    G --> H[Press # when done]
    H --> I[Send digipogs to user]
    I -->|Success| J[Show Deposit OK]
    I -->|Fail| K[Show Deposit FAIL]
```

---

## 🎛️ Starting Deposit Mode

From the main menu:

| Key | Action |
|---|---|
| `B` | Start Deposit mode |

Deposit mode begins by resetting the deposit state and showing the ID entry screen.

When deposit starts, the machine resets:

- destination user ID
- deposit count
- IR beam timing state
- cooldown state
- beam timing start time

The user then sees:

```txt
Enter ID
Enter:
```

---

## 🔢 Step 1 — Enter User ID

The user enters the ID of the account that should receive the digipogs.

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

Scan an NFC card while on the ID entry screen.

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

If the API fails for another reason, the LCD shows:

```txt
Bad ID/WiFi
Try again
```

---

## 👤 Step 3 — Confirm User

If the ID exists, the machine shows a confirmation screen.

Example:

```txt
ID 123 Name
*=No  #=Yes
```

| Key | Action |
|---|---|
| `#` | Confirm user and begin scanning |
| `*` | Go back to ID entry |

This prevents sending digipogs to the wrong person.

---

## 👁️ Step 4 — Insert Pogs

After the ID is confirmed, the machine enters scanning mode.

LCD:

```txt
Deposit mode
Count: 0  #=done
```

Now the user inserts physical pogs into the deposit chute.

The machine watches the **deposit IR sensor** and counts each valid pog.

---

## 🎯 How Counting Works

The deposit sensor is connected to:

```txt
GPIO 35
```

The machine reads the analog value and compares it to the calibrated deposit threshold.

```txt
beam broken = analog value > deposit threshold
```

When a pog blocks the IR beam:

1. Beam break starts
2. Machine times how long the beam stays blocked
3. Beam clears
4. Duration is checked
5. If valid, deposit count increases

---

## 🛡️ Anti-Tamper Beam Timing

The deposit system does not count every beam break automatically.

It only counts beam breaks that last within a valid timing window.

| Setting | Value |
|---|---:|
| Minimum beam time | 2 ms |
| Maximum beam time | 30 ms |
| Deposit cooldown | 150 ms |

If the beam is blocked too quickly or too long, the machine treats it as tampering.

Examples of suspicious behavior:

- waving something too fast through the sensor
- leaving an object in the chute
- covering the sensor
- trying to trick the beam repeatedly

---

## 🚨 Tamper Response

If the beam duration is outside the valid range, the machine stops the deposit.

LCD:

```txt
TAMPER
Beam time bad
```

Then it resets:

- beam timing state
- deposit count
- destination ID
- deposit state
- trade mode

The machine returns to the main menu.

No digipogs are sent.

---

## ➕ Valid Pog Count

If the beam duration is valid and cooldown has passed, the machine increases the deposit count by 1.

The LCD updates the count:

```txt
Deposit mode
Count: 1  #=done
```

The cooldown prevents one pog from being counted multiple times.

---

## ✅ Step 5 — Finish Deposit

When the user is done inserting pogs, they press:

```txt
#
```

The machine calculates digipogs using the deposit conversion rate.

```txt
digipogs = deposit count × 90
```

Current deposit rate:

| Physical | Digital |
|---|---:|
| 1 pog | 90 digipogs |

---

## 🌐 Step 6 — Send Transfer

The ESP32 sends a Formbar transfer from the kiosk account to the user.

| Field | Value |
|---|---|
| From | Kiosk account |
| To | User ID |
| Amount | Count × 90 |
| Reason | `Pogs -> Digi` |
| PIN | Kiosk account PIN |

The user does **not** provide a PIN during deposit because the kiosk is sending digipogs to them.

---

## 🎉 Success

If the API transfer succeeds, the LCD shows:

```txt
Deposit OK
+<amount> dpogs
```

Example:

```txt
Deposit OK
+270 dpogs
```

The machine logs the successful deposit and returns to the main menu.

---

## ❌ Failure

If the API transfer fails, the LCD shows:

```txt
Deposit FAIL
<reason>
```

Possible causes:

- WiFi issue
- API issue
- kiosk account PIN issue
- backend rejection
- invalid transfer response

The debug OTA site will usually show the more detailed API response.

---

## 🔙 Cancel Behavior

### While entering ID

| Situation | Press `*` |
|---|---|
| Entry is empty | Return to main menu |
| Entry has digits | Clear entry |

### While confirming ID

| Press | Action |
|---|---|
| `*` | Go back to ID entry |
| `#` | Start scanning |

### While scanning pogs

| Press | Action |
|---|---|
| `*` | Cancel deposit and return to ID entry |
| `#` | Finish deposit and send transfer |

---

## 📡 NFC During Deposit

NFC is only allowed during the **ID entry** part of deposit.

It is intentionally disabled during scanning.

This matters because NFC polling can interfere with timing-sensitive deposit detection.

During deposit scanning, the machine should focus only on:

- IR sensor timing
- pog counting
- keypad finish/cancel input

---

## 🧪 Debugging Deposit

Use the OTA debug page for testing.

| Tool | Use |
|---|---|
| IR Live | Watch raw deposit sensor values |
| IR Scan 10s | Log min/avg/max sensor readings |
| Keypad Live | Confirm `#` and `*` work |
| Limit Live | Confirm safety switch state |
| Debug Log | Check deposit count and API errors |

---

## ⚠️ Common Problems

### Deposit does not count pogs

Possible causes:

- deposit IR sensor not aligned
- threshold too high
- sensor plugged into wrong pin
- beam is not being broken
- pog moves outside the sensor path
- analog value does not cross threshold

Use **IR Live** and block the sensor manually. The deposit raw value should clearly change.

---

### Deposit says TAMPER

Possible causes:

- pog is moving too slowly
- beam is blocked too long
- object is stuck in chute
- threshold is too sensitive
- sensor alignment is causing a long beam break

The valid beam window is currently very strict: **2–30 ms**.

---

### Deposit counts twice

Possible causes:

- cooldown too short
- sensor sees multiple reflections
- pog bounces in chute
- beam clears and breaks again

Current deposit cooldown is:

```txt
150 ms
```

---

### Deposit API fails

Possible causes:

- WiFi disconnected
- kiosk PIN incorrect
- backend rejected transfer
- Formbar API unavailable
- kiosk account lacks digipogs

Check the OTA debug log for the full API response.

---

## ✅ Deposit Checklist

Before testing real deposits:

- [ ] LCD shows deposit ID entry
- [ ] Keypad can enter ID
- [ ] NFC can fill ID on ID screen
- [ ] ID validation works
- [ ] Confirm screen shows correct user
- [ ] Deposit IR raw value changes when blocked
- [ ] Deposit count increases for a real pog
- [ ] Tamper triggers if beam is blocked too long
- [ ] `#` finishes deposit
- [ ] API transfer succeeds
- [ ] LCD shows correct digipog amount
- [ ] Machine returns to main menu

---

## 🧾 Code References

| File | Purpose |
|---|---|
| `deposit.cpp` | Main deposit flow and IR counting |
| `nfc_auth.cpp` | NFC ID fill during deposit ID entry |
| `config.cpp` | Deposit rate, sensor timing, cooldown |
| `hardware.cpp` | IR calibration |
| `formbar.cpp` | API transfer and user validation |