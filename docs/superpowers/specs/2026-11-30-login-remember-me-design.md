# Login Remember Me

## Decision

Remember **email + password** on the mobile login screen when the user checks **Remember me**.

## Behavior

- Checkbox under password; restored checked if credentials were saved.
- On **successful** login with checked → persist email + password in secure storage.
- On **successful** login with unchecked → clear saved credentials.
- On login open → prefill from storage when present.
- Logout does **not** clear remembered credentials (session keys only).

## Storage

Secure keys: `remember_me`, `remembered_email`, `remembered_password`.

## Out of scope

Backend changes; JWT / refresh lifetime; biometrics.
