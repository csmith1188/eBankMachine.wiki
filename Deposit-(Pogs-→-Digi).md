## Flow
1. Enter ID
2. Confirm ID (API lookup)
3. Scan pogs using IR beam
4. Press # to finish
5. Send deposit to API

## Conversion
- DIGIPOGS_PER_POG_DEPOSIT :contentReference[oaicite:1]{index=1}

## IR Detection
- Uses analog threshold
- Beam break must be within strict timing range

## Anti-Tamper
If beam timing is abnormal:
- Cancels deposit
- Resets system
- Returns to menu :contentReference[oaicite:2]{index=2}