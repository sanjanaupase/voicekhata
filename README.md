# Voice Khata

Voice-first udhar (credit) ledger for kirana shopkeepers in India.
Tap Record, speak an entry, check the card, and tap Add to khata.

## What it does

- Records a spoken entry in Hindi, English, or Marathi.
- Reads out name, item, amount, and date, then asks for confirmation.
- Saves entries to the browser and shows today's list and totals.
- Shows a per-customer khata summary.
- Undo for 10 seconds after saving. Delete any row.

## Example

Say: "Arijit bought five rupees milk"

Result:

| Name   | Item | Date  | Price |
|--------|------|-------|-------|
| Arijit | Milk | today | ₹5    |

## Run locally

```bash
python3 -m http.server 8080
```

Open http://localhost:8080 in Chrome.

Or with Docker:

```bash
docker compose up --build
```

Open http://localhost:8080.

## Files

- `index.html`: the whole app (HTML, CSS, JavaScript)
- `Dockerfile`: serves the page with nginx
- `docker-compose.yml`: one-command start
- `README.md`: this file

## Notes

- No API keys, no login, no backend.
- Data is stored in browser localStorage under `vk_v4`.
- Uses the browser Web Speech API. Chrome on Android or desktop works best.
- WhatsApp reminders and payments are demo-only and not sent.

## Limits

- Speech recognition depends on the browser and can mishear names or amounts. Every entry is confirmed before saving.
- Name matching is simple: exact or near-exact match on the first word.
- Built as a prototype for a 1-hour submission, not production use.
