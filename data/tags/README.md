# PawVault Public Tag Records (`data/tags/`)

Store one JSON file per published QR tag using the uppercase tag ID as filename, e.g. `data/tags/PV-XX22G2.json`.

## Allowed Non-Sensitive Fields Only
```json
{
  "tagCode": "PV-XX22G2",
  "name": "Abg",
  "species": "Rabbit",
  "breed": "",
  "isLostModeActive": false,
  "lastSeenArea": "",
  "lostNote": "",
  "allergies": ""
}
```

## Privacy Rules
- Never put full home addresses, exact GPS coordinates, personal emails, or raw phone/WhatsApp numbers in `data/tags/*.json`.
- Keep `lastSeenArea` limited to a general neighborhood/area only when `isLostModeActive` is `true`.
