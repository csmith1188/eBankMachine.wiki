# 🔌 Hardware

The eBank Machine hardware is built around an **ESP32** controller. It connects the user interface, NFC reader, IR sensors, servo dropper, and safety switch into one physical kiosk system.

The main hardware goals are:

- Detect pog movement accurately
- Drop pogs reliably
- Read/write NFC cards
- Give clear user feedback
- Recover safely from jams or failed drops

---

## 🧩 Main Components

<table>
<tr>
<td width="50%">

### 🧠 ESP32  
Main controller for the entire machine.

Handles:

- WiFi
- OTA web server
- API requests
- keypad input
- LCD output
- NFC communication
- sensor reading
- servo control

</td>
<td width="50%">

### 📺 16x2 I2C LCD  
Displays menu prompts, errors, confirmations, and transaction status.

Used for:

- entering IDs
- entering PINs
- transfer status
- drop/deposit progress
- error messages

</td>
</tr>

<tr>
<td>

### 🔢 4x4 Matrix Keypad  
Main manual input device.

Used for:

- selecting modes
- entering IDs
- entering PINs
- confirming actions
- canceling actions

</td>
<td>

### 📡 PN532 NFC Reader  
Reads and writes NFC cards.

Used for:

- card login
- loading ID
- loading encrypted PIN
- writing new cards

</td>
</tr>

<tr>
<td>

### 👁️ IR Drop Sensor  
Detects pogs leaving the dropper.

Used during:

- Digi → Pogs withdraw
- debug drop tests
- inventory tracking

</td>
<td>

### 👁️ IR Deposit Sensor  
Detects pogs entering the deposit chute.

Used during:

- Pogs → Digi deposit
- beam timing validation
- anti-tamper detection

</td>
</tr>

<tr>
<td>

### ⚙️ Servo Motor  
Controls the pog dropper mechanism.

Used to:

- move the dropper down
- move the dropper up
- unjam the machine

</td>
<td>

### 🛑 Limit Switch  
Safety switch for jam/limit detection.

Used to:

- stop motion
- prevent damage
- trigger recovery
- start refund handling if needed

</td>
</tr>
</table>

---

## 📌 Pinout

### I2C Bus

| Device | SDA | SCL |
|---|---:|---:|
| LCD + PN532 NFC | GPIO 21 | GPIO 22 |

The LCD and PN532 share the ESP32 I2C bus.

---

### Keypad Pins

| Keypad Line | ESP32 Pin |
|---|---:|
| Row 1 | GPIO 19 |
| Row 2 | GPIO 18 |
| Row 3 | GPIO 33 |
| Row 4 | GPIO 32 |
| Column 1 | GPIO 25 |
| Column 2 | GPIO 26 |
| Column 3 | GPIO 27 |
| Column 4 | GPIO 13 |

The keypad is a 4x4 matrix with rows mapped to **19, 18, 33, 32** and columns mapped to **25, 26, 27, 13**.

---

### Sensors and Actuators

| Part | ESP32 Pin | Notes |
|---|---:|---|
| Drop IR sensor | GPIO 34 | Analog input |
| Deposit IR sensor | GPIO 35 | Analog input |
| Servo signal | GPIO 14 | Servo control |
| Limit switch | GPIO 23 | Active LOW |
| Built-in LED | GPIO 2 | Mirrors limit switch state |

---

## 🔢 Keypad Layout

```txt
┌───┬───┬───┬───┐
│ 1 │ 2 │ 3 │ A │
├───┼───┼───┼───┤
│ 4 │ 5 │ 6 │ B │
├───┼───┼───┼───┤
│ 7 │ 8 │ 9 │ C │
├───┼───┼───┼───┤
│ * │ 0 │ # │ D │
└───┴───┴───┴───┘
```

### Normal Menu Controls

| Key | Function |
|---|---|
| `A` | Withdraw / Digi → Pogs |
| `B` | Deposit / Pogs → Digi |
| `C` | Student → Student transfer |
| `D` | NFC card write mode |
| `*` | Cancel / back |
| `#` | Confirm / continue |

---

## 👁️ IR Sensor System

The machine uses two separate IR detection systems.

<table>
<tr>
<td width="50%">

### Drop IR Sensor

The drop IR sensor detects when a pog exits the dropper.

It is used to count how many pogs were physically dispensed.

</td>
<td width="50%">

### Deposit IR Sensor

The deposit IR sensor detects when a pog is inserted into the machine.

It is also used for anti-tamper checking by measuring how long the beam is blocked.

</td>
</tr>
</table>

---

## 🎯 IR Calibration

On boot, the machine automatically calibrates the IR sensors.

The calibration process:

1. Reads each sensor many times
2. Calculates a baseline
3. Adds an offset
4. Saves the final trigger threshold

The current code sets each threshold to:

```txt
threshold = baseline + 300
```

This happens for both the drop sensor and deposit sensor.

---

## 📥 Deposit Beam Timing

The deposit sensor does more than just detect a beam break.

It measures how long the beam is blocked. If the beam is blocked for too little or too much time, the machine treats it as tampering.

| Setting | Value |
|---|---:|
| Minimum valid beam time | 2 ms |
| Maximum valid beam time | 30 ms |
| Deposit cooldown | 150 ms |

These values help reject fake inputs, stuck objects, or attempts to trick the deposit sensor.

---

## 📤 Drop Detection

During withdraw, the servo starts the dropper and the drop IR sensor watches for pogs passing through.

The drop system:

- waits briefly after the drop starts
- detects rising IR threshold crossings
- counts each valid pog
- applies a cooldown to avoid double-counting
- stops once the target number is reached

The drop cooldown is currently **500 ms**.

---

## ⚙️ Servo System

The servo controls the physical pog dropper.

| Servo Position | Purpose |
|---|---|
| Neutral | Stop / idle |
| Down | Start dropping pogs |
| Up | Recovery / unjam |

Current configured values:

| Setting | Value |
|---|---:|
| Neutral | 1403 µs |
| Down | 1653 µs |
| Up | 1153 µs |

These are defined from the neutral value plus or minus 250 microseconds.

---

## 🛑 Limit Switch Safety

The limit switch is used as a safety and jam-detection system.

When the limit switch is triggered, the machine:

1. Stops the servo
2. Stops the current drop
3. Resets the drop state
4. Runs an unjam/recovery movement
5. Sends a refund if needed
6. Returns to the main menu

The switch is configured as **active LOW**, meaning the pressed state reads LOW.

---

## 🔄 Refund Interaction

The limit switch is connected to the refund system during real withdraws.

If the machine fails after charging the user but before dropping every pog, it calculates the remaining pogs and refunds the matching digipogs.

Debug/manual drops are blocked from creating refunds.

This prevents test drops from accidentally sending money back to a user.

---

## 📡 NFC Hardware

The NFC reader is a **PN532** module.

It is used for:

- reading user cards
- writing new cards
- loading ID automatically
- loading encrypted PIN automatically

The NFC reader shares the I2C bus with the LCD.

### Important NFC Notes

- Keep the reader away from large metal parts if possible.
- Avoid placing the NFC antenna directly against the servo or wiring bundles.
- NFC scanning should only happen on safe entry screens so it does not interrupt deposit/drop timing.

---

## 📺 LCD Hardware

The LCD is a 16x2 I2C display.

It uses address:

```txt
0x27
```

The LCD is used for direct user feedback, including:

- mode selection
- ID entry
- PIN entry
- transfer confirmation
- drop/deposit progress
- error messages
- jam/recovery status

---

## 🔌 Power Notes

The ESP32 should not be expected to power everything directly.

Recommended power setup:

| Part | Power Recommendation |
|---|---|
| ESP32 | USB or regulated 5V input |
| Servo | Separate stable 5V supply |
| PN532 | 3.3V or 5V depending on module |
| LCD | Usually 5V |
| IR sensors | Match sensor module requirements |

### Servo Warning

The servo can cause voltage drops. If the ESP32 resets when the servo moves, the servo power is probably unstable.

Use:

- separate servo power
- shared ground between ESP32 and servo supply
- enough current for servo startup/load

---

## 🧪 Hardware Testing

Use the OTA debug page to test hardware without running full transactions.

Recommended tests:

| Test | What It Checks |
|---|---|
| I2C Scan | LCD + NFC bus detection |
| Keypad Live | Keypad wiring and ghosting |
| IR Live | Drop/deposit sensor values |
| Limit Live | Limit switch state |
| Servo Up/Down | Servo direction and movement |
| Drop 1 | Dropper + IR count behavior |
| NFC ID Scan | Card read behavior |

---

## ⚠️ Known Hardware Issues

### Keypad Ghosting

The keypad has had issues where pressing one button sometimes registers as that button and another(like 1 and 2 going back and forth while pressing 1).

Likely causes:

- row/column wiring issue
- weak connection
- keypad matrix fault
- pin noise
- debounce/scan timing

---

### IR Miscounts

Possible causes:

- bad threshold
- reflective pogs
- ambient light
- sensor alignment
- pog moving too slowly
- beam blocked too long

Use **IR Live** and **IR Scan** on the debug page to compare raw values against thresholds.

---

### NFC Missed Reads

Possible causes:

- card not held still long enough
- antenna too close to metal
- I2C issue
- weak wiring
- NFC polling conflict with another timing-sensitive mode

---

### Servo Jitter or Reset

Possible causes:

- servo drawing too much current
- no shared ground
- weak 5V supply
- signal wire too long/noisy

---

## ✅ Hardware Checklist

Before testing transactions, verify:

- [ ] ESP32 boots
- [ ] LCD displays startup message
- [ ] I2C scan finds expected devices
- [ ] Keypad detects correct keys
- [ ] NFC card can be scanned
- [ ] Drop IR sensor changes when blocked
- [ ] Deposit IR sensor changes when blocked
- [ ] Servo moves up and down correctly
- [ ] Limit switch changes state correctly
- [ ] Servo power does not reset ESP32
- [ ] Grounds are shared between power supplies