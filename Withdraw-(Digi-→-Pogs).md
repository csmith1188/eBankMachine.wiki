## Flow
1. Enter FROM ID
2. Confirm ID (API lookup)
3. Enter PIN
4. Enter amount (pogs)
5. Confirm transaction
6. Transfer digipogs via API
7. Drop pogs physically

## Conversion
Uses:
- DIGIPOGS_PER_POG_WITHDRAW :contentReference[oaicite:0]{index=0}

## Safety
- Limit switch stops dropping
- Auto refund triggered if interrupted
- Inventory tracking prevents over-drop

## Debug
- Press C 3x → drop 1 pog
- Press D 3x → unjam motor