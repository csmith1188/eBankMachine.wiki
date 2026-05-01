# 🧠 Software Architecture

The eBank Machine firmware is organized as a modular ESP32 project. Each major feature is separated into its own `.cpp` file, while shared constants, globals, enums, and function declarations are kept in `eBankMachine.h`.

The firmware is built around:

- state machines
- repeated tick functions
- hardware abstraction helpers
- Formbar API calls
- OTA web debugging
- NFC read/write support

---

## 🧩 Architecture Summary

```mermaid
flowchart TD
    A[eBankMachine.ino Main Loop] --> B[keypadTick]
    A --> C[otaTick]
    A --> D[dropTick]
    A --> E[depositTick]
    A --> F[nfcAuthTick]
    A --> G[nfcWriteTick]
    A --> H[refundTick]
    A --> I[limitSwitchTick]

    B --> J[Mode Router]
    J --> K[Withdraw]
    J --> L[Deposit]
    J --> M[Student Transfer]
    J --> N[NFC Write]
    J --> O[Testing]

    K --> P[Formbar API]
    L --> P
    M --> P
    H --> P

    D --> Q[Servo + Drop IR]
    E --> R[Deposit IR]
    F --> S[PN532 NFC]
    G --> S
    C --> T[OTA Debug Web Server]
```

---

## 📁 File Breakdown

| File | Purpose |
|---|---|
| `eBankMachine.ino` | Main Arduino sketch and loop |
| `eBankMachine.h` | Shared declarations, enums, constants, globals, prototypes |
| `globals.cpp` | Global objects and shared runtime state |
| `config.cpp` | WiFi, API, conversion rates, timing values, servo values |
| `hardware.cpp` | Hardware setup, IR calibration, limit switch, servo helpers |
| `keypad_router.cpp` | Reads keypad and routes keys based on current mode |
| `ui.cpp` | LCD display helper functions |
| `net.cpp` | WiFi connection/reconnection logic |
| `formbar.cpp` | API transfer and user lookup functions |
| `withdraw.cpp` | Digi → Pogs withdraw flow |
| `deposit.cpp` | Pogs → Digi deposit flow |
| `student_transfer.cpp` | Student-to-student transfer flow |
| `ntag.cpp` | NFC card writing, reading, encryption, and parsing |
| `nfc_auth.cpp` | NFC login/fill behavior during ID/PIN entry |
| `drop.cpp` | Physical pog dropping and drop IR counting |
| `refund_tick.cpp` | Pending refund retry system |
| `testing.cpp` | Testing mode logic |
| `ota_web.cpp` | OTA upload page and debug website |
| `card_update.cpp` | Stub/old card update mode |

---

## 🏁 Startup Flow

When the ESP32 boots, the firmware initializes the hardware and prepares the machine for use.

Typical startup order:

1. Configure GPIO pins
2. Initialize keypad
3. Start I2C bus
4. Initialize LCD
5. Initialize NFC reader
6. Calibrate IR sensors
7. Check limit switch
8. Connect WiFi when needed
9. Start OTA/debug server once WiFi is available
10. Show main menu

---

## 🔁 Main Loop Design

The machine uses a tick-based loop instead of blocking everything inside one mode.

Each tick function checks one part of the system and exits quickly unless it needs to act.

Example structure:

```cpp
void loop() {
  otaTick();
  keypadTick();
  limitSwitchTick();
  dropTick();
  depositTick();
  nfcAuthTick();
  nfcWriteTick();
  refundTick();
}
```

This keeps the system responsive while multiple background systems are active.

---

## 🎛️ Main Mode System

The main mode is stored in:

```cpp
tradeMode
```

Only one primary mode should be active at a time.

| Mode | Meaning |
|---|---|
| `MODE_SELECT` | Main menu |
| `MODE_DIGI_TO_REAL` | Withdraw flow |
| `MODE_REAL_TO_DIGI` | Deposit flow |
| `MODE_STU_TO_STU` | Student transfer flow |
| `MODE_NFC_WRITE` | NFC card writing |
| `MODE_UPDATE_CARD` | Old/stub card mode |
| `MODE_TESTING` | Debug testing mode |

The keypad router checks `tradeMode` and sends each key to the correct handler.

---

## 🔢 Keypad Routing

All keypad input goes through:

```cpp
keypadTick()
```

The keypad router:

1. Scans the keypad
2. Debounces input
3. Prevents repeated held-key input
4. Rejects multi-key glitches
5. Routes the key to the current mode handler

Mode routing:

| Current Mode | Handler |
|---|---|
| `MODE_SELECT` | Starts selected mode |
| `MODE_DIGI_TO_REAL` | `handleWithdrawKey()` |
| `MODE_REAL_TO_DIGI` | `handleDepositKey()` |
| `MODE_STU_TO_STU` | `handleStudentTransferKey()` |
| `MODE_NFC_WRITE` | `handleNfcWriteKey()` |
| `MODE_UPDATE_CARD` | `handleCardKey()` |
| `MODE_TESTING` | `handleTestingKey()` |

---

## 📤 Withdraw Architecture

Withdraw is handled in:

```cpp
withdraw.cpp
```

Withdraw uses:

```cpp
wzState
```

| State | Purpose |
|---|---|
| `WZ_ENTER_FROM` | Enter paying user ID |
| `WZ_CONFIRM_FROM` | Confirm paying user |
| `WZ_ENTER_PIN` | Enter PIN |
| `WZ_ENTER_POGS` | Enter pog amount |
| `WZ_CONFIRM` | Confirm withdrawal |

Once confirmed, withdraw calls the Formbar transfer API.

If the API succeeds, it starts the physical dropper with:

```cpp
startDrop(amount);
```

If the API fails, it shows an error and returns to the menu.

---

## 📥 Deposit Architecture

Deposit is handled in:

```cpp
deposit.cpp
```

Deposit uses:

```cpp
depState
```

| State | Purpose |
|---|---|
| `DEP_ENTER_ID` | Enter receiving user ID |
| `DEP_CONFIRM_ID` | Confirm receiving user |
| `DEP_SCANNING` | Count inserted pogs |

During scanning, `depositTick()` reads the deposit IR sensor.

It counts only valid beam breaks, then sends a Formbar transfer from the kiosk account to the user.

---

## 👥 Student Transfer Architecture

Student transfer is handled in:

```cpp
student_transfer.cpp
```

It uses:

```cpp
stState
```

| State | Purpose |
|---|---|
| `ST_ENTER_FROM` | Enter sender ID |
| `ST_CONFIRM_FROM` | Confirm sender |
| `ST_ENTER_PIN` | Enter sender PIN |
| `ST_ENTER_TO` | Enter receiver ID |
| `ST_CONFIRM_TO` | Confirm receiver |
| `ST_ENTER_AMOUNT` | Enter amount |
| `ST_CONFIRM_SEND` | Confirm transfer |

This flow performs two API transfers:

1. Main student-to-student transfer
2. Tax transfer to the kiosk account

---

## 📡 NFC Architecture

NFC logic is split into two files:

| File | Purpose |
|---|---|
| `ntag.cpp` | Card read/write, NDEF parsing, AES encryption |
| `nfc_auth.cpp` | Using cards to fill ID/PIN fields |

---

## 🔐 NFC Card Authentication

NFC auth is handled by:

```cpp
nfcAuthTick()
```

It only runs on safe entry screens.

| Mode | NFC Allowed |
|---|---|
| Withdraw | From ID and PIN |
| Deposit | ID only |
| Student Transfer | From ID, PIN, To ID |

NFC auth is disabled during deposit scanning and physical dropping because those operations depend on precise sensor timing.

---

## ✍️ NFC Card Writing

NFC writing happens in:

```cpp
ntag.cpp
```

NFC write mode flow:

1. Enter card ID
2. Enter card PIN
3. Hold NFC card on reader
4. Encrypt PIN using card UID
5. Write card data
6. Read card back to verify
7. Wait for card removal

---

## 🔒 NFC Encryption Design

The card PIN is not stored as plain text on new cards.

The machine derives a card-specific AES key using:

```txt
master key + NFC UID
```

Then it encrypts the PIN and stores the encrypted PIN as text on the card.

This means the same PIN written to two different cards produces different encrypted data because each card has a different UID.

---

## 🌐 API Architecture

API logic is handled in:

```cpp
formbar.cpp
```

Main API functions:

| Function | Purpose |
|---|---|
| `formbarTransferEx()` | Sends a digipog transfer |
| `formbarTransfer()` | Older wrapper transfer function |
| `formbarUserExists()` | Checks if a user ID exists |
| `trySendRefundNow()` | Sends pending refunds |

The API is used by:

- withdraw
- deposit
- student transfer
- refund system
- user ID confirmation

---

## 🧾 Transfer Payload

Transfers send a JSON body similar to:

```json
{
  "from": 1,
  "to": 2,
  "amount": 90,
  "reason": "Pogs -> Digi",
  "pin": 1234,
  "pool": false
}
```

The exact values depend on the mode.

---

## 📺 UI Architecture

LCD display helpers are in:

```cpp
ui.cpp
```

Common UI functions:

| Function | Purpose |
|---|---|
| `showMsg()` | Show a two-line message |
| `showModeMenu()` | Show main menu |
| `showEntry()` | Show number entry screen |
| `clearEntryLine()` | Clear typed input |
| `showConfirmWithdraw()` | Confirm withdraw amount |
| `showDepositScanning()` | Show deposit count |
| `showConfirmId()` | Show ID/name confirmation |

The LCD is intentionally simple because it is only 16x2.

---

## 🧪 OTA Debug Architecture

OTA and debug web logic are handled in:

```cpp
ota_web.cpp
```

The web server provides:

| Route | Purpose |
|---|---|
| `/` | Login page |
| `/serverIndex` | OTA upload page |
| `/update` | Firmware upload endpoint |
| `/debug` | Main debug UI |
| `/debug.txt` | Raw debug/status text |
| `/debug/status` | JSON status endpoint |
| `/debug/clear` | Clear debug log |
| `/reboot` | Restart ESP32 |
| `/test/enter` | Enter testing mode |
| `/test/exit` | Exit testing mode |
| `/test/i2cscan` | Run I2C scan |
| `/test/keypad` | Keypad live test |
| `/test/ir` | IR live test |
| `/test/limit` | Limit switch live test |

---

## 🧰 Debug Log System

Debug logging is stored in a fixed-size buffer.

Debug messages are added with:

```cpp
dbgPrintf()
```

The log is shown on:

```txt
/debug
/debug.txt
```

The buffer automatically drops old text if it gets full.

This avoids using too much ESP32 memory.

---

## 👁️ IR Sensor Architecture

IR setup and calibration are handled in:

```cpp
hardware.cpp
```

Drop and deposit logic are separate:

| System | File | Sensor |
|---|---|---|
| Drop detection | `drop.cpp` | Drop IR |
| Deposit detection | `deposit.cpp` | Deposit IR |

Both sensors are calibrated at boot.

The calibration logic:

```txt
threshold = baseline + 300
```

---

## 📤 Dropper Architecture

Physical dropping is handled in:

```cpp
drop.cpp
```

Important variables:

| Variable | Meaning |
|---|---|
| `targetDrops` | Number of pogs requested |
| `droppedCount` | Number of pogs detected |
| `motionState` | Whether the machine is currently dropping |
| `currencyCount` | Estimated remaining inventory |

Drop flow:

1. `startDrop(count)`
2. Servo moves down
3. Drop IR sensor counts pogs
4. Count reaches target
5. Servo stops
6. Inventory decreases
7. Machine returns to menu

---

## 🛑 Limit Switch Architecture

Limit switch logic is handled in:

```cpp
hardware.cpp
```

The limit switch is checked by:

```cpp
limitSwitchTick()
```

When triggered during a drop:

1. Stop the servo
2. Stop current motion
3. Calculate refund if needed
4. Run unjam/recovery movement
5. Try refund
6. Return to main menu

Debug drops are blocked from creating refunds.

---

## 🔄 Refund Architecture

Refund retry logic is handled in:

```cpp
refund_tick.cpp
```

Refunds use these variables:

| Variable | Purpose |
|---|---|
| `refundPending` | Whether refund still needs to send |
| `refundToId` | User receiving refund |
| `refundDigipogs` | Refund amount |
| `nextRefundTryAt` | Next retry time |

If refund sending fails, the machine waits and retries later.

---

## ⚙️ Configuration Architecture

Configuration values are stored in:

```cpp
config.cpp
```

Important categories:

| Category | Examples |
|---|---|
| WiFi | SSID, password |
| API | transfer URL, API key, user lookup URL |
| Kiosk account | kiosk ID, kiosk PIN |
| Conversion rates | withdraw rate, deposit rate |
| IR timing | sample rate, cooldowns, beam windows |
| Servo | neutral, up, down pulse widths |
| OTA | hostname, OTA password |

---

## 🧠 Global State

Shared runtime state lives in:

```cpp
globals.cpp
```

Examples:

| State | Purpose |
|---|---|
| `tradeMode` | Current main mode |
| `wzState` | Withdraw state |
| `depState` | Deposit state |
| `stState` | Student transfer state |
| `nfcwState` | NFC write state |
| `motionState` | Dropper motion state |
| `currencyCount` | Estimated pog inventory |
| `testView` | Current testing view |

---

## 🧪 Testing Mode Architecture

Testing mode is handled in:

```cpp
testing.cpp
```

Testing mode supports:

- keypad live view
- IR live view
- limit switch live view
- I2C scan
- servo testing from the web UI

Testing mode should not perform real transactions.

---

## 🧯 Error Handling Strategy

The firmware tries to fail safely.

| Failure | Response |
|---|---|
| Bad ID | Show error and retry |
| No WiFi | Show error and retry |
| API transfer failure | Do not drop/send, show error |
| Deposit tamper | Stop deposit and return to menu |
| Limit switch | Stop motion and recover |
| Refund failure | Save refund and retry |
| NFC write failure | Show error and return to menu |
| Busy machine | Reject unsafe action |

---

## 🛡️ Safety Rules in Software

The software follows these safety rules:

- Never drop pogs unless the API transfer succeeds.
- Never count NFC polling during deposit scanning.
- Never create refunds from debug drops.
- Never move the servo if another motion is active.
- Stop immediately if the limit switch triggers.
- Return to the menu after major errors.

---

## ✅ Architecture Checklist

When editing the firmware, check:

- [ ] New mode has a clear enum/state
- [ ] Keypad routing goes to the correct handler
- [ ] Long actions still allow OTA handling when possible
- [ ] Debug/manual actions cannot trigger real refunds
- [ ] API failures do not trigger physical actions
- [ ] NFC polling is only active on safe screens
- [ ] LCD messages fit in 16 characters per line
- [ ] Sensor thresholds are tested after hardware changes
- [ ] Servo actions check `motionState`
- [ ] Failed flows return to `MODE_SELECT`

---

## 🧾 Related Pages

| Page | Purpose |
|---|---|
| [Hardware](Hardware) | Physical components and wiring |
| [Modes](Modes) | Main operating modes |
| [Deposit Flow](Deposit-(Pogs-→-Digi)) | Deposit process |
| [Withdraw Flow](Withdraw-(Digi-→-Pogs)) | Withdraw process |
| [NFC System](NFC-System) | NFC cards and encryption |
| [Debug & OTA](Debug-&-OTA) | Web debug and firmware update tools |