# 🎛️ Modes

The eBank Machine runs as a state-based system. Only one major mode is active at a time.

The current main mode is stored in:

```cpp
tradeMode
```

Each mode controls what the keypad does, what the LCD shows, and which background tasks are allowed to run.

---

## 🧠 Simple Summary

```mermaid
flowchart TD
    A[MODE_SELECT Main Menu] --> B[A: Withdraw]
    A --> C[B: Deposit]
    A --> D[C: Student Transfer]
    A --> E[D: NFC Write]

    B --> F[MODE_DIGI_TO_REAL]
    C --> G[MODE_REAL_TO_DIGI]
    D --> H[MODE_STU_TO_STU]
    E --> I[MODE_NFC_WRITE]

    A --> J[Web Debug]
    J --> K[MODE_TESTING]

    F --> A
    G --> A
    H --> A
    I --> A
    K --> A
```

---

## 📋 Mode List

| Mode | Purpose |
|---|---|
| `MODE_SELECT` | Main menu / idle mode |
| `MODE_DIGI_TO_REAL` | Withdraw digipogs into physical pogs |
| `MODE_REAL_TO_DIGI` | Deposit physical pogs into digipogs |
| `MODE_STU_TO_STU` | Transfer digipogs between students |
| `MODE_NFC_WRITE` | Write a user ID + encrypted PIN to an NFC card |
| `MODE_UPDATE_CARD` | Old/stub card update mode |
| `MODE_TESTING` | Debug/testing mode controlled by keypad or OTA website |

---

## 🏠 MODE_SELECT — Main Menu

`MODE_SELECT` is the default idle mode.

LCD:

```txt
    Welcome!
 Select a mode
```

From this screen, the keypad selects which system flow starts.

| Key | Action |
|---|---|
| `A` | Start Withdraw |
| `B` | Start Deposit |
| `C` | Start Student Transfer |
| `D` | Start NFC Card Write |
| `B` pressed 3 times | Show IP address |

---

## 📤 MODE_DIGI_TO_REAL — Withdraw

Withdraw mode converts **digipogs** into physical **pogs**.

The user enters:

1. From ID
2. PIN
3. Number of pogs to withdraw

Then the machine:

1. Sends a Formbar API transfer
2. Waits for approval
3. Starts the physical dropper
4. Counts dropped pogs with the drop IR sensor
5. Returns to the main menu

---

### Withdraw State Machine

Withdraw mode uses:

```cpp
wzState
```

| State | Purpose |
|---|---|
| `WZ_ENTER_FROM` | Enter the user ID that is paying |
| `WZ_CONFIRM_FROM` | Confirm the user ID/name |
| `WZ_ENTER_PIN` | Enter the user PIN |
| `WZ_ENTER_POGS` | Enter how many pogs to withdraw |
| `WZ_CONFIRM` | Confirm final withdrawal |

---

### Withdraw Controls

| Key | Action |
|---|---|
| Digits | Enter ID, PIN, or pog amount |
| `#` | Continue / confirm |
| `*` | Clear, go back, or cancel |
| `D` pressed 3 times | Short unjam movement |

---

## 📥 MODE_REAL_TO_DIGI — Deposit

Deposit mode converts physical **pogs** into **digipogs**.

The user enters or scans the destination ID, confirms the user, inserts pogs, then presses `#` to finish.

The machine:

1. Counts pogs using the deposit IR sensor
2. Calculates digipogs
3. Sends a transfer from the kiosk account to the user
4. Returns to the main menu

---

### Deposit State Machine

Deposit mode uses:

```cpp
depState
```

| State | Purpose |
|---|---|
| `DEP_ENTER_ID` | Enter destination user ID |
| `DEP_CONFIRM_ID` | Confirm destination ID/name |
| `DEP_SCANNING` | Count inserted pogs |

---

### Deposit Controls

| Key | Action |
|---|---|
| Digits | Enter destination ID |
| `#` | Confirm ID / finish deposit |
| `*` | Clear, go back, or cancel |

---

## 👥 MODE_STU_TO_STU — Student Transfer

Student transfer mode sends digipogs from one student to another.

The sender enters:

1. From ID
2. PIN
3. To ID
4. Amount

The machine validates both IDs before sending the transfer.

A transfer tax is also calculated and sent to the kiosk account.

---

### Student Transfer State Machine

Student transfer mode uses:

```cpp
stState
```

| State | Purpose |
|---|---|
| `ST_ENTER_FROM` | Enter sender ID |
| `ST_CONFIRM_FROM` | Confirm sender ID/name |
| `ST_ENTER_PIN` | Enter sender PIN |
| `ST_ENTER_TO` | Enter receiver ID |
| `ST_CONFIRM_TO` | Confirm receiver ID/name |
| `ST_ENTER_AMOUNT` | Enter amount to send |
| `ST_CONFIRM_SEND` | Confirm final transfer |

---

### Student Transfer Controls

| Key | Action |
|---|---|
| Digits | Enter ID, PIN, or amount |
| `#` | Continue / confirm |
| `*` | Clear, go back, or cancel |

---

## 📡 MODE_NFC_WRITE — NFC Card Write

NFC write mode creates or updates a user NFC card.

The user enters:

1. Card ID
2. Card PIN

Then the machine waits for a card to be held on the NFC reader.

The PIN is encrypted before being written to the card.

---

### NFC Write State Machine

NFC write mode uses:

```cpp
nfcwState
```

| State | Purpose |
|---|---|
| `NFCW_ENTER_ID` | Enter the ID to write |
| `NFCW_ENTER_PIN` | Enter the PIN to encrypt and write |
| `NFCW_WAIT_HOLD` | Wait for card to be held steady |
| `NFCW_WRITING` | Reserved/write step |
| `NFCW_VERIFY` | Reserved/verify step |
| `NFCW_WAIT_REMOVE` | Wait for card removal after success |

---

### NFC Write Controls

| Key | Action |
|---|---|
| Digits | Enter ID or PIN |
| `#` | Continue |
| `*` | Cancel and return to menu |

---

## 🧪 MODE_TESTING — Testing Mode

Testing mode is used for hardware debugging.

It can be entered from the OTA debug website.

Testing mode is used to test:

- keypad
- IR sensors
- limit switch
- I2C scan
- servo movement

---

### Testing Views

Testing mode uses:

```cpp
testView
```

| View | Purpose |
|---|---|
| `TEST_VIEW_MENU` | Testing menu |
| `TEST_VIEW_KEYPAD` | Show last keypad key |
| `TEST_VIEW_IR` | Show live IR raw values |
| `TEST_VIEW_LIMIT` | Show limit switch state |

---

### Testing Controls

| Key | Action |
|---|---|
| `A` | Keypad test |
| `B` | IR live test |
| `C` | Limit switch test |
| `D` or `#` | I2C scan |
| `*` | Exit testing mode |

---

## 🧾 MODE_UPDATE_CARD — Stub Mode

`MODE_UPDATE_CARD` currently exists as a stub.

It displays a card mode message, then returns to the main menu.

This mode is not currently used for the main NFC write flow.

The real NFC write system uses:

```cpp
MODE_NFC_WRITE
```

---

## 🔁 Background Ticks

The machine does not run everything only inside one big loop. Instead, different background “tick” functions run repeatedly.

These ticks check hardware, web requests, NFC, motion, and refunds.

| Tick Function | Purpose |
|---|---|
| `keypadTick()` | Reads keypad and routes input |
| `otaTick()` | Handles web/OTA requests |
| `dropTick()` | Counts pogs during physical dropping |
| `depositTick()` | Counts pogs during deposit scanning |
| `nfcAuthTick()` | Reads NFC cards on allowed entry screens |
| `nfcWriteTick()` | Handles NFC card writing |
| `refundTick()` | Retries pending refunds |
| `limitSwitchTick()` | Watches jam/safety switch |

---

## 🔐 NFC Mode Rules

NFC authentication is not active everywhere.

It is only allowed on safe entry screens:

| Mode | NFC Allowed During |
|---|---|
| Withdraw | From ID entry, PIN entry |
| Deposit | ID entry only |
| Student Transfer | From ID, PIN, To ID |
| NFC Write | Card write flow |

NFC is intentionally disabled during deposit scanning and physical dropping because those are timing-sensitive hardware operations.

---

## 🛑 Safety Rules

The machine should follow these mode safety rules:

| Rule | Reason |
|---|---|
| Do not drop unless API transfer succeeds | Prevents giving free pogs |
| Do not scan NFC during deposit counting | Prevents timing interference |
| Do not create refunds from debug drops | Prevents fake refunds |
| Stop motion if limit switch triggers | Prevents jams/damage |
| Return to menu after major failures | Keeps machine recoverable |

---

## 🧪 Debug / OTA Mode Access

The OTA debug website can control testing without needing to go through normal user flows.

Common debug actions:

| Action | Purpose |
|---|---|
| Enter Test | Puts machine in testing mode |
| Exit Test | Returns to menu |
| I2C Scan | Checks I2C devices |
| Keypad Live | Tests keypad input |
| IR Live | Tests IR raw values |
| Limit Live | Tests limit switch |
| Servo Up/Down | Tests servo movement |
| Drop 1 | Tests physical dropper |
| Drop All | Timing/debug drop test |

---

## ✅ Mode Checklist

When testing modes, verify:

- [ ] Main menu appears on boot
- [ ] `A` starts Withdraw
- [ ] `B` starts Deposit
- [ ] `C` starts Student Transfer
- [ ] `D` starts NFC Write
- [ ] `*` cancels or goes back correctly
- [ ] `#` confirms correctly
- [ ] NFC only works on allowed screens
- [ ] Deposit scanning does not run NFC polling
- [ ] Debug mode can be entered from the OTA website
- [ ] Failed flows return to the main menu
- [ ] Servo/drop modes do not start while machine is busy

---

## 🧾 Code References

| File | Purpose |
|---|---|
| `eBankMachine.h` | Main mode and state enum definitions |
| `keypad_router.cpp` | Routes keypad input based on current mode |
| `withdraw.cpp` | Withdraw mode |
| `deposit.cpp` | Deposit mode |
| `student_transfer.cpp` | Student transfer mode |
| `ntag.cpp` | NFC write mode |
| `nfc_auth.cpp` | NFC login/fill behavior |
| `testing.cpp` | Testing mode |
| `ota_web.cpp` | Web debug controls |