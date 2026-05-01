# 🏧 eBank Machine

The **eBank Machine** is an ESP32-powered kiosk that converts between physical **pogs** and digital currency (**digipogs**) using the Formbar API.

It combines hardware control, NFC authentication, IR detection, OTA debugging, and backend transfers into one system.

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🔁 Digi → Pogs  
Withdraw digipogs and receive physical pogs.

</td>
<td width="50%">

### 📥 Pogs → Digi  
Deposit physical pogs and receive digipogs.

</td>
</tr>

<tr>
<td>

### 👥 Student → Student Transfers  
Send digipogs between students with transfer tax.

</td>
<td>

### 📡 NFC Card Reading/Writing  
Use NFC cards for ID and encrypted PIN entry.

</td>
</tr>

<tr>
<td>

### 🛠️ OTA Updates + Debug Panel  
Upload firmware and test hardware from the web interface.

</td>
<td>

### 🛡️ Anti-Tamper IR Detection  
IR sensors detect valid pog movement and reject suspicious input.

</td>
</tr>

<tr>
<td>

### 🔄 Automatic Refund System  
Refunds remaining digipogs if a drop fails or jams.

</td>
<td>

### 🔒 Secure Card PIN Storage  
PINs are encrypted before being written to NFC cards.

</td>
</tr>
</table>

---

## 📚 Navigation

<table>
<tr>
<td width="50%">

### 🔌 [Hardware](Hardware)

Components, wiring, pinout, sensors, servo, NFC, LCD, keypad, and schematic notes.

</td>
<td width="50%">

### 🧠 [Software Architecture](Software-Architecture)

Main firmware structure, file breakdown, state machines, and tick/update loops.

</td>
</tr>

<tr>
<td>

### 🎛️ [Modes](Modes)

Overview of all machine modes, including withdraw, deposit, transfer, NFC write, and testing.

</td>
<td>

### 📥 [Deposit Flow](Deposit-(Pogs-→-Digi))

Step-by-step explanation of how physical pog deposits are counted and submitted.

</td>
</tr>

<tr>
<td>

### 📤 [Withdraw Flow](Withdraw-(Digi-→-Pogs))

Step-by-step explanation of digipog withdrawal and physical pog dropping.

</td>
<td>

### 👥 [Student Transfer](Student-→-Student-Transfer)

How student-to-student transfers work, including PIN validation and tax.

</td>
</tr>

<tr>
<td>

### 📡 [NFC System](NFC-System)

Card format, encrypted PIN storage, NFC authentication, and compatibility.

</td>
<td>

### 🧪 [Debug & OTA](Debug-&-OTA)

Debug website, live logs, test mode, servo controls, IR testing, and OTA updates.

</td>
</tr>
</table>

---

## 🧩 System Summary

| Part | Purpose |
|---|---|
| ESP32 | Main controller |
| PN532 NFC | Reads and writes NFC cards |
| 4x4 Keypad | Manual user input |
| I2C LCD | User feedback |
| IR Sensors | Detect pog drops and deposits |
| Servo | Controls pog dropper mechanism |
| Limit Switch | Jam / safety detection |
| Formbar API | Handles digital balance transfers |
| OTA Website | Firmware updates and debugging |

---

## 🔄 Basic Flow

```mermaid
flowchart TD
    A[User selects mode] --> B[Enter ID/PIN or scan NFC]
    B --> C[ESP32 validates input]
    C --> D[Formbar API transfer]
    D -->|Success| E[Machine performs action]
    D -->|Fail| F[Show error on LCD]
    E --> G[Update display and debug log]
```

--- 

## ⚠️ Important Notes
- The machine should never drop pogs unless the API transfer succeeds.
- NFC is only used on safe entry screens so it does not interfere with deposit/drop IR timing.
- Debug drops must not create refunds.
- Limit switch recovery should stop motion and reset safely.