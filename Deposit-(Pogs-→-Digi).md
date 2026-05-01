# 📥 Deposit Flow (Pogs → Digi)

The deposit flow lets a user insert physical **pogs** into the machine and receive **digipogs** through the Formbar API.

The machine counts physical pogs using the **deposit IR sensor**, then sends a digital transfer from the kiosk account to the selected user.

---

## 🧠 Simple Summary

```mermaid
flowchart TD
    A[User selects Deposit] --> B[Enter ID or scan NFC]
    B --> C[Validate ID with Formbar API]
    C -->|Valid| D[Confirm user]
    C -->|Invalid| E[Show error and retry]
    D --> F[Insert pogs]
    F --> G[IR sensor counts valid pogs]
    G --> H[Press # when done]
    H --> I[Send digipogs to user]
    I -->|Success| J[Show Deposit OK]
    I -->|Fail| K[Show Deposit FAIL]