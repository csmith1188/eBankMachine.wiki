# 📡 NFC System

The NFC system lets the eBank Machine use physical NFC cards for faster user input.

Cards can store:

- user ID
- encrypted PIN
- optional name field
- optional website field

The machine uses the **PN532 NFC reader** over I2C.

---

## 🧠 Simple Summary

```mermaid
flowchart TD
    A[NFC Card] --> B[PN532 Reader]
    B --> C[ESP32]
    C --> D{Current Screen?}

    D -->|ID Entry| E[Fill ID Field]
    D -->|PIN Entry| F[Decrypt PIN and Fill PIN Field]
    D -->|NFC Write Mode| G[Write ID + Encrypted PIN]
    D -->|Unsafe Screen| H[Ignore NFC]

    G --> I[Verify Card Data]
    I --> J[Wait for Card Removal]
```

---

## 🧩 NFC Hardware

The machine uses a **PN532** NFC module.

| Item | Value |
|---|---|
| NFC module | PN532 |
| Communication | I2C |
| SDA | GPIO 21 |
| SCL | GPIO 22 |
| Card type | NTAG / NDEF-style tag |

The PN532 shares the I2C bus with the LCD.

---

## 🎯 What NFC Is Used For

<table>
<tr>
<td width="50%">

### 🔢 Fast ID Entry

Instead of typing an ID manually, a user can scan a card.

The machine reads the stored ID and fills the entry field automatically.

</td>
<td width="50%">

### 🔐 Fast PIN Entry

On PIN screens, the machine can scan the card, decrypt the stored PIN, and fill the PIN field.

The LCD still masks it as stars.

</td>
</tr>

<tr>
<td>

### ✍️ Card Writing

The machine can write new cards from the keypad.

The operator enters an ID and PIN, then holds a card on the reader.

</td>
<td>

### ✅ Verification

After writing a card, the machine reads it back to make sure the ID and encrypted PIN match what was written.

</td>
</tr>
</table>

---

## 🧾 Card Data Format

The NFC card is written as a 4-record NDEF-style payload.

| Record | Type | Meaning |
|---|---|---|
| 1 | URI | Website field |
| 2 | Text | Name field |
| 3 | Text | User/Formbar ID |
| 4 | Text | PIN field |

For new cards, record 4 stores the **encrypted PIN hex string**, not the plain PIN.

---

## 🧱 Default Written Values

When writing cards, the current system writes:

| Field | Value |
|---|---|
| Website | `0` |
| Name | `0` |
| ID | Entered user ID |
| PIN field | Encrypted PIN hex |

The website and name fields exist for compatibility/future use.

---

## 🔐 PIN Encryption

New NFC cards do **not** store the PIN as plain text.

The PIN is encrypted before being written to record 4.

Encryption design:

```txt
card-specific key = SHA256(master key + card UID)
AES key = first 16 bytes of SHA256 result
encrypted PIN = AES-128 encrypt(PIN)
stored PIN field = encrypted bytes as 32-character hex string
```

This makes the encrypted PIN tied to the specific physical card.

---

## 🧠 Why Card UID Matters

Each NFC card has a unique UID.

The machine uses that UID when deriving the encryption key.

That means:

- the same PIN encrypts differently on different cards
- copying the encrypted PIN field to another card should not decrypt correctly
- the physical card identity is part of the security design

---

## 🔢 Encrypted PIN Format

The encrypted PIN is stored as a 32-character hex string.

Why 32 characters?

| Item | Size |
|---|---:|
| AES block | 16 bytes |
| Hex characters per byte | 2 |
| Stored hex length | 32 characters |

Example format:

```txt
A1B2C3D4E5F60718293A4B5C6D7E8F90
```

---

## 📖 Reading a Card

When a card is scanned, the machine:

1. Reads the card UID
2. Reads NDEF records from the tag
3. Extracts the ID field
4. Extracts the PIN field
5. Checks whether PIN field is encrypted or plain
6. Decrypts encrypted PIN if needed
7. Fills the correct entry field depending on the current screen

---

## 🔙 Old Card Compatibility

The system supports both:

| Card Type | PIN Field |
|---|---|
| Old/plain card | Digits only |
| New/encrypted card | 32-character hex string |

If record 4 is all digits, the machine treats it as a plain PIN.

If record 4 is 32 hex characters, the machine treats it as encrypted.

This lets older cards continue working while newer cards use encryption.

---

## ✍️ Writing a New Card

NFC write mode starts from the main menu.

| Key | Action |
|---|---|
| `D` | Start NFC write mode |

The write flow:

1. Enter card ID
2. Enter card PIN
3. Hold NFC card on reader
4. Machine waits until card is held steady
5. Machine encrypts PIN using card UID
6. Machine writes 4-record card data
7. Machine reads card back for verification
8. Machine shows success
9. Machine waits for card removal

---

## 🖥️ NFC Write LCD Flow

### Step 1 — Enter ID

```txt
Write Card ID
Enter:
```

### Step 2 — Enter PIN

```txt
Write Card PIN
Enter:
```

PIN digits are masked:

```txt
****
```

### Step 3 — Hold Card

```txt
HOLD CARD...
*=cancel
```

### Step 4 — Writing

```txt
Writing...
```

### Step 5 — Success

```txt
WRITE OK
REMOVE CARD
```

---

## ✅ Write Verification

After writing, the machine reads the card back.

Verification checks:

| Check | Purpose |
|---|---|
| Card can be read | Confirms write did not fail completely |
| Read ID matches entered ID | Confirms correct user ID |
| Read encrypted PIN matches written encrypted PIN | Confirms encrypted PIN field was written correctly |

If verification fails:

```txt
VERIFY FAIL
```

---

## ❌ NFC Write Failures

### Encryption failure

```txt
ENC FAIL
```

Possible causes:

- no UID
- invalid PIN
- NFC read failure before encryption

---

### Write failure

```txt
WRITE FAIL
Tag locked?
```

Possible causes:

- locked NFC tag
- bad tag
- card removed too early
- PN532 communication issue
- wrong tag type

---

### Verify failure

```txt
VERIFY FAIL
```

Possible causes:

- card moved during write
- write partially failed
- readback failed
- data mismatch

---

## 📥 NFC During Deposit

NFC is allowed only during deposit ID entry.

| Deposit Screen | NFC Behavior |
|---|---|
| ID entry | Fill destination ID |
| Confirm ID | Disabled |
| Scanning pogs | Disabled |

NFC is disabled while counting deposited pogs because deposit counting is timing-sensitive.

---

## 📤 NFC During Withdraw

NFC is allowed during:

| Withdraw Screen | NFC Behavior |
|---|---|
| FROM ID entry | Fill user ID |
| PIN entry | Fill decrypted PIN |
| POGS entry | Disabled |
| Confirm screens | Disabled |
| Dropping | Disabled |

---

## 👥 NFC During Student Transfer

NFC is allowed during:

| Transfer Screen | NFC Behavior |
|---|---|
| FROM ID entry | Fill sender ID |
| PIN entry | Fill decrypted sender PIN |
| TO ID entry | Fill receiver ID |
| Amount entry | Disabled |
| Confirm screens | Disabled |

---

## 🛑 Safe Screen Rules

NFC scanning is intentionally limited.

It should not run during:

- physical dropping
- deposit scanning
- API processing screens
- confirmation screens
- servo recovery
- busy/motion states

Reason:

> NFC polling can take time and may interfere with sensor timing or user flow.

---

## 🧪 Debugging NFC

Use the OTA debug page.

| Tool | Use |
|---|---|
| NFC ID 10s | Scan for a card ID |
| Debug Log | Check NFC read/write messages |
| I2C Scan | Confirm PN532 is present on I2C |
| Keypad Live | Confirm `D`, `#`, and `*` work |
| Status Badges | Check mode and motion state |

---

## ⚠️ Common Problems

### Card does not scan

Possible causes:

- card not close enough
- card removed too quickly
- PN532 wiring issue
- I2C issue
- metal blocking antenna
- wrong card type

---

### Card scans but ID does not load

Possible causes:

- card has no valid ID record
- record 3 is missing or invalid
- card format is not the expected 4-record layout
- NFC was scanned on a disabled screen

---

### PIN does not load

Possible causes:

- card scanned on a non-PIN screen
- encrypted PIN failed to decrypt
- card UID does not match encryption key
- record 4 is missing
- PIN field is invalid

---

### WRITE FAIL

Possible causes:

- tag is locked
- card moved during writing
- bad card
- PN532 communication issue
- card does not support NTAG page writes

---

### VERIFY FAIL

Possible causes:

- write partially succeeded
- card moved before verify
- readback failed
- encrypted PIN did not match expected value

---

## 🔐 Security Notes

### Good

- PIN is encrypted on new cards
- encryption key depends on card UID
- old cards still work
- card write verifies data

### Weaknesses

- master key is stored in firmware
- if firmware is extracted, the master key can be found
- plain old cards are still accepted
- NFC cards are not true secure elements

This system is safer than plain-text PIN storage, but it should not be treated like bank-grade security.

---

## ✅ NFC Checklist

Before relying on NFC:

- [ ] I2C scan detects the PN532
- [ ] Card can be detected by NFC ID scan
- [ ] NFC write mode starts with `D`
- [ ] ID entry works
- [ ] PIN entry masks digits
- [ ] Holding card writes successfully
- [ ] Write verification succeeds
- [ ] Card removal returns to menu
- [ ] Card fills ID during withdraw
- [ ] Card fills PIN during withdraw
- [ ] Card fills ID during deposit
- [ ] Card fills FROM ID during transfer
- [ ] Card fills PIN during transfer
- [ ] Card fills TO ID during transfer
- [ ] NFC does not run during deposit scanning
- [ ] NFC does not run during dropping

---

## 🧾 Code References

| File | Purpose |
|---|---|
| `ntag.cpp` | NFC card read/write, NDEF parsing, AES encryption |
| `nfc_auth.cpp` | NFC ID/PIN auto-fill during normal flows |
| `eBankMachine.h` | NFC states, prototypes, PN532 config |
| `config.cpp` | NFC polling timing |
| `globals.cpp` | PN532 object and NFC write state |
| `keypad_router.cpp` | Routes `D` to NFC write mode |