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

The LCD and PN532 share the ESP32 I2C bus. The project uses GPIO **21** for SDA and GPIO **22** for SCL. :contentReference[oaicite:0]{index=0}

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

The keypad is a 4x4 matrix with rows mapped to **19, 18, 33, 32** and columns mapped to **25, 26, 27, 13**. :contentReference[oaicite:1]{index=1}

---

### Sensors and Actuators

| Part | ESP32 Pin | Notes |
|---|---:|---|
| Drop IR sensor | GPIO 34 | Analog input |
| Deposit IR sensor | GPIO 35 | Analog input |
| Servo signal | GPIO 14 | Servo control |
| Limit switch | GPIO 23 | Active LOW |
| Built-in LED | GPIO 2 | Mirrors limit switch state |

The drop sensor uses GPIO **34**, the deposit sensor uses GPIO **35**, the servo uses GPIO **14**, and the limit switch uses GPIO **23**. :contentReference[oaicite:2]{index=2}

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