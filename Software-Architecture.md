# Software Architecture

The system is modular and split into multiple `.cpp` files.

## Core Files
- `globals.cpp` → global state + hardware objects
- `config.cpp` → constants (WiFi, API, conversion rates)
- `hardware.cpp` → servo, IR, limit switch logic
- `ui.cpp` → LCD display helpers
- `net.cpp` → WiFi handling
- `formbar.cpp` → API communication

## Feature Modules
- `withdraw.cpp` → Digi → Pogs
- `deposit.cpp` → Pogs → Digi
- `student_transfer.cpp` → user-to-user transfer
- `ntag.cpp` → NFC read/write
- `drop.cpp` → physical pog dropping
- `refund_tick.cpp` → retry failed refunds

## Input Handling
- `keypad_router.cpp` routes all keypad input to correct mode

## Flow Control
The system uses:
- `tradeMode` → current mode
- state machines like:
  - `WizardState` (withdraw)
  - `DepositState`
  - `StuWizardState`