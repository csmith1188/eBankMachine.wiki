## Hardware
- PN532 over I2C

## Write Flow
1. Enter ID
2. Hold card for 600ms
3. Write NDEF data
4. Verify by reading back
5. Remove card

## Data Stored
- Website
- Name
- Formbar ID
- PIN

## Format
Uses NDEF records:
- URI record
- Text records

## Safety
- Requires hold (prevents accidental writes)
- Verifies write before success message :contentReference[oaicite:4]{index=4}