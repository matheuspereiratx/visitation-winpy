# Windows Python — Visitation desk check

A small Windows Python project (Python) for this. Confirms approved visitors at a secure facility desk.

The desk captures a face and matches it to the pre-cleared visitor record before entry.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Running it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Related

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Rough edges are mine; let me know and I'll patch them.
