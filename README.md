# Pen Lab

A tiny fake store for practising tracking fixes: dataLayer -> Google Tag Manager -> GA4 and Meta, with breaks planted on purpose.
Lab only: no real orders, no real ad clicks.

## Pages
- `go.html`: pretends to be the redirect after an ad click. `?mode=broken` drops every URL parameter.
- `index.html`: landing page. Shows the URL parameters it received.
- `product.html`: "Buy now" creates a paid order 1001, 1002, ... in this browser; "Pay later" creates a pending one (like Klarna). The email field is kept in this browser for the server hand-off, never in the URL.
- `thankyou.html`: pushes the purchase to the dataLayer. Switches: `SEND_ONCE` (drill 4: send each order once) and `PAID_ONLY` (send only paid orders). The lab-only panel downloads the order file the server script needs.

GTM container: `GTM-WN4RCT89` (already in `index.html`, `product.html` and `thankyou.html`; `go.html` has no GTM on purpose).
Meta: Pixel base + Purchase tags in GTM; the Purchase eventID is the order number.

## Server side (not in this repo)
`capi_send.py` runs on your own computer and plays the store's server: it sends the same Purchase to Meta's Conversions API with the same order number as event_id, only for paid orders. Server code and tokens never go into this public repo.

## Notebook
One line per drill. Symptom first, in the words a client would use.

| Date | Drill | Symptom (what I saw) | Where I looked | Cause | Fix | Proof |
|---|---|---|---|---|---|---|
| | | | | | | |
