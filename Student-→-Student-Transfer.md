# 👥 Student → Student Transfer

The student transfer flow lets one user send **digipogs** directly to another user.

The machine validates both student IDs, checks the sender PIN through the Formbar API, sends the main transfer, then sends a separate transfer tax to the kiosk account.

---

## 🧠 Simple Summary

```mermaid
flowchart TD
    A[User selects Student Transfer] --> B[Enter FROM ID or scan NFC]
    B --> C[Validate FROM ID]
    C -->|Valid| D[Confirm sender]
    C -->|Invalid| E[Show error and retry]
    D --> F[Enter PIN or scan NFC]
    F --> G[Enter TO ID or scan NFC]
    G --> H[Validate TO ID]
    H -->|Valid| I[Confirm receiver]
    H -->|Invalid| J[Show error and retry]
    I --> K[Enter amount]
    K --> L[Confirm send]
    L --> M[Send main transfer]
    M -->|Success| N[Send tax transfer]
    M -->|Fail| O[Show Transfer FAIL]
    N -->|Success| P[Show Transfer OK]
    N -->|Fail| Q[Show Tax Error]
```

---

## 🎛️ Starting Student Transfer Mode

From the main menu:

| Key | Action |
|---|---|
| `C` | Start Student → Student transfer |

The machine resets:

- sender ID
- sender PIN
- receiver ID
- transfer amount
- transfer state

LCD:

```txt
From ID
Enter:
```

---

## 🔢 Step 1 — Enter FROM ID

The **FROM ID** is the student account sending digipogs.

The ID can be entered in two ways:

<table>
<tr>
<td width="50%">

### 🔢 Keypad

Type the sender ID manually.

Then press:

```txt
#
```

</td>
<td width="50%">

### 📡 NFC Card

Scan the sender NFC card while on the FROM ID screen.

The card ID is loaded into the entry field.

</td>
</tr>
</table>

---

## ✅ Step 2 — Validate FROM ID

After pressing `#`, the ESP32 checks whether the sender ID exists using the Formbar user lookup API.

If WiFi is missing:

```txt
No WiFi
Try again
```

If the ID does not exist:

```txt
ID Not Found
Try again
```

If lookup fails for another reason:

```txt
Bad ID/WiFi
Try again
```

---

## 👤 Step 3 — Confirm Sender

If the sender ID is valid, the machine shows a confirmation screen.

Example:

```txt
ID 123 Name
*=No  #=Yes
```

| Key | Action |
|---|---|
| `#` | Confirm sender and continue to PIN |
| `*` | Go back to FROM ID entry |

This helps avoid sending from the wrong account.

---

## 🔐 Step 4 — Enter Sender PIN

After confirming the sender, the user enters the sender PIN.

LCD:

```txt
From PIN
Enter:
```

The PIN can be entered in two ways:

<table>
<tr>
<td width="50%">

### 🔢 Keypad

Type the PIN manually.

The LCD masks the digits:

```txt
****
```

</td>
<td width="50%">

### 📡 NFC Card

Scan the sender NFC card while on the PIN screen.

The machine decrypts and loads the stored PIN.

</td>
</tr>
</table>

Press `#` to continue.

If the PIN field is empty or invalid:

```txt
Invalid PIN
```

---

## 🔢 Step 5 — Enter TO ID

The **TO ID** is the student account receiving digipogs.

LCD:

```txt
To ID
Enter:
```

The receiver ID can be entered in two ways:

<table>
<tr>
<td width="50%">

### 🔢 Keypad

Type the receiver ID manually.

Then press:

```txt
#
```

</td>
<td width="50%">

### 📡 NFC Card

Scan the receiver NFC card while on the TO ID screen.

The card ID is loaded into the entry field.

</td>
</tr>
</table>

---

## ✅ Step 6 — Validate TO ID

After pressing `#`, the ESP32 checks whether the receiver ID exists.

If WiFi is missing:

```txt
No WiFi
Try again
```

If the receiver ID does not exist:

```txt
ID Not Found
Try again
```

If lookup fails for another reason:

```txt
Bad ID/WiFi
Try again
```

---

## 👤 Step 7 — Confirm Receiver

If the receiver ID is valid, the machine shows a confirmation screen.

Example:

```txt
ID 456 Name
*=No  #=Yes
```

| Key | Action |
|---|---|
| `#` | Confirm receiver and continue to amount |
| `*` | Go back to TO ID entry |

---

## 💸 Step 8 — Enter Amount

The user enters how many digipogs to send.

LCD:

```txt
Amount
Enter:
```

After typing the amount, press:

```txt
#
```

If the amount is invalid:

```txt
Invalid AMT
```

---

## ✅ Step 9 — Confirm Send

The machine asks for final confirmation.

Example:

```txt
Send 100?
*=No  #=Yes
```

| Key | Action |
|---|---|
| `#` | Send transfer |
| `*` | Cancel and return to main menu |

---

## 🧾 Transfer Tax

Student transfers include a **5% tax**, rounded up.

Formula:

```txt
tax = ceil(amount × 0.05)
```

In code, the tax is calculated as:

```cpp
tax = (amount * 5 + 99) / 100
```

Examples:

| Amount Sent | Tax | Total Removed From Sender |
|---:|---:|---:|
| 1 | 1 | 2 |
| 20 | 1 | 21 |
| 100 | 5 | 105 |
| 101 | 6 | 107 |

The tax is sent to the kiosk account.

---

## 🌐 Step 10 — Main Transfer

When confirmed, the machine sends the main Formbar transfer.

| Field | Value |
|---|---|
| From | Sender ID |
| To | Receiver ID |
| Amount | Entered amount |
| Reason | `Stu -> Stu` |
| PIN | Sender PIN |

LCD:

```txt
Processing...
Please wait
```

If the main transfer fails:

```txt
Transfer FAIL
<reason>
```

The tax transfer is **not** attempted if the main transfer fails.

---

## 🌐 Step 11 — Tax Transfer

If the main transfer succeeds, the machine sends a second transfer for the tax.

| Field | Value |
|---|---|
| From | Sender ID |
| To | Kiosk account |
| Amount | Calculated tax |
| Reason | `Transfer Tax` |
| PIN | Sender PIN |

If the tax transfer fails:

```txt
Tax Error
<reason>
```

Important: at this point, the main transfer already succeeded. The machine currently shows an error and returns to the menu.

---

## 🎉 Success

If both transfers succeed, the LCD shows:

```txt
Transfer OK
Tax:<tax> Total:<total>
```

Example:

```txt
Transfer OK
Tax:5 Total:105
```

Then the machine returns to the main menu.

---

## ❌ Failure Cases

### Sender ID fails

The machine stays in sender ID entry and asks the user to try again.

### Sender PIN fails

The Formbar API rejects the main transfer.

Common reasons:

- invalid PIN
- PIN not set up
- not enough balance
- account issue

### Receiver ID fails

The machine stays in receiver ID entry and asks the user to try again.

### Main transfer fails

The machine does not send tax.

### Tax transfer fails

The receiver may already have received the main amount, but the kiosk did not receive tax.

This should be watched in the debug log.

---

## 🔙 Cancel Behavior

### Entry screens

| Situation | Press `*` |
|---|---|
| Entry is empty | Return to main menu |
| Entry has digits | Clear entry |

### Confirm sender

| Press | Action |
|---|---|
| `*` | Go back to FROM ID |
| `#` | Continue to PIN |

### Confirm receiver

| Press | Action |
|---|---|
| `*` | Go back to TO ID |
| `#` | Continue to amount |

### Confirm send

| Press | Action |
|---|---|
| `*` | Cancel and return to main menu |
| `#` | Process transfer |

---

## 📡 NFC During Student Transfer

NFC is allowed on these screens:

| Screen | NFC Action |
|---|---|
| FROM ID | Loads sender card ID |
| From PIN | Loads decrypted sender card PIN |
| TO ID | Loads receiver card ID |

NFC is disabled on confirmation and amount screens.

---

## 🧪 Debugging Student Transfer

Use the OTA debug log to inspect failed transfers.

| Tool | Use |
|---|---|
| Keypad Live | Confirm keypad input |
| NFC ID Scan | Check card ID reading |
| Debug Log | View API response and failure reason |
| Status Badges | Check WiFi/mode state |

Useful things to check:

- sender ID is valid
- receiver ID is valid
- sender PIN is correct
- sender has enough digipogs for amount + tax
- tax transfer is not failing after the main transfer succeeds

---

## ⚠️ Common Problems

### Transfer says invalid PIN

Possible causes:

- wrong PIN typed
- wrong card scanned
- card PIN failed to decrypt
- sender account does not have a PIN set

---

### Receiver gets money but tax fails

This means the main transfer succeeded, but the second transfer failed.

Possible causes:

- backend rejected second transfer
- sender no longer had enough balance after main transfer
- API issue
- PIN issue on second request

This flow is not atomic, so both transfers are separate API calls.

---

### Same account transfer fails

If the sender ID and receiver ID are the same, the API may reject the transfer.

The LCD should show the shortened error reason if error parsing is enabled.

---

### NFC fills the wrong field

NFC fills based on the current transfer state:

| State | NFC Fill |
|---|---|
| `ST_ENTER_FROM` | Sender ID |
| `ST_ENTER_PIN` | Sender PIN |
| `ST_ENTER_TO` | Receiver ID |

If the wrong card is scanned, clear the field with `*` and scan again.

---

## ✅ Student Transfer Checklist

Before testing real transfers:

- [ ] `C` starts student transfer
- [ ] FROM ID entry works
- [ ] NFC fills sender ID
- [ ] Sender ID validation works
- [ ] Sender confirmation screen appears
- [ ] PIN entry masks digits
- [ ] NFC fills sender PIN
- [ ] TO ID entry works
- [ ] NFC fills receiver ID
- [ ] Receiver ID validation works
- [ ] Amount entry works
- [ ] Final confirmation appears
- [ ] Main transfer succeeds
- [ ] Tax transfer succeeds
- [ ] LCD shows tax and total
- [ ] Failed transfers do not crash the machine
- [ ] Machine returns to main menu

---

## 🧾 Code References

| File | Purpose |
|---|---|
| `student_transfer.cpp` | Main student transfer flow |
| `nfc_auth.cpp` | NFC fill for FROM ID, PIN, and TO ID |
| `formbar.cpp` | API transfer and user lookup |
| `ui.cpp` | Confirmation and entry screens |
| `config.cpp` | Kiosk account ID/PIN |
| `keypad_router.cpp` | Routes `C` to student transfer mode |