## Components
- ESP32
- Servo (continuous rotation)
- IR sensors (drop + deposit)
- Limit switch
- LCD (I2C)
- Keypad (4x4)
- PN532 NFC reader

## Servo
- Neutral: ~1403 µs
- Down: +250 µs
- Up: -250 µs :contentReference[oaicite:5]{index=5}

## IR Sensors
- Drop sensor → counts pogs leaving
- Deposit sensor → counts pogs entering

## Limit Switch
- Stops motion immediately
- Triggers unjam routine
- Can initiate refund :contentReference[oaicite:6]{index=6}