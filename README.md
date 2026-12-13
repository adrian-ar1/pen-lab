# Pen Lab

A tiny store for practising tracking fixes: dataLayer -> Google Tag Manager -> GA4 and Meta, with breaks planted on purpose.
Lab only: no real orders, no real ad clicks.

## Pages
- `go.html`: pretends to be the redirect after an ad click. `?mode=broken` drops every URL parameter.
- `index.html`: landing page. Shows the URL parameters it received.
- `product.html`: "Buy now" creates a paid order 1001, 1002, ... in this browser; "Pay later" creates a pending one (like Klarna). The email field is kept in this browser for the server hand-off, never in the URL.
- `thankyou.html`: pushes the purchase to the dataLayer. Switches: `SEND_ONCE` (drill 4: send each order once) and `PAID_ONLY` (send only paid orders). Since 13 Dec 2026 both are `true` (the fixes from P1). The lab-only panel downloads the order file the server script needs.

GTM container: `GTM-WN4RCT89` (already in `index.html`, `product.html` and `thankyou.html`; `go.html` has no GTM on purpose).
Meta: Pixel base + Purchase tags in GTM; the Purchase eventID is the order number.

## Server side (not in this repo)
`capi_send.py` runs on your own computer and plays the store's server: it sends the same Purchase to Meta's Conversions API with the same order number as event_id, only for paid orders. Server code and tokens never go into this public repo.

## P1 notebook: one paid purchase, counted once in Meta (Pixel + Conversions API)

**Lab:** Pen Lab, a test store on GitHub Pages with test orders. Browser side: Meta Pixel through web GTM. Server side: `capi_send.py`, which plays the store's server and sends the same Purchase to the Conversions API. Each fault below is one that buyers describe in job posts. I planted it in the lab, traced it, and fixed it.

**The rule I tested:** Meta keeps one purchase when the browser copy and the server copy share the same dataset, event name and event ID within 48 hours. If the IDs differ, Meta can still match the copies through `fbp`, but only when the browser copy arrives first.

### Runs

| Run | Order | Symptom (as buyers write it) | Where I looked | Cause | Fix | Proof |
|---|---|---|---|---|---|---|
| 0 Clean | 1004 | "Is my pixel deduplicating with CAPI?" | Test Events: the server row | none | Order number as the event ID on both roads; the server sends hashed email, `fbp` and `fbc` | Server row "Deduplicated"; store 1 vs Meta 1. `proof/run0-1004-dedup.png` |
| 0 Display check | 1005 | "Test Events shows two browser rows" | DevTools, Network, filter `ev=Purchase` | Not a fault: Test Events shows a deduplicated pair's browser copy twice | none | Network shows one send. `proof/run0-1005-network-one-send.png` |
| 1 Keys differ | 1006 | "Meta shows more purchases than the store" | Test Events | The server's event ID (`web-1006`) differs from the browser's (`1006`) | (see 1b) | Still "Deduplicated": Meta matched the copies by `fbp`; store 1 vs Meta 1 |
| 1b Keys differ, no buyer IDs | 1007 | "Meta shows more purchases than the store" | Test Events: browser `1007` and server `web-1007`, both "Processed" | Different keys, and no `fbp` on the server copy, so nothing links the two | Same event ID on both roads; pass `fbp` to the server | Store 1 vs Meta 2. `proof/run1b-1007-two-ids.png` |
| 1b First try | 1007 | "CAPI events dropped to almost zero" | The script's output: Meta refused with error 100 | The server message held only a user agent, which isn't enough buyer data | Send the visitor's IP plus at least one buyer ID (hashed email, `fbp` or `fbc`) | Resent with IP: accepted |
| 2 Reload | 1008, 1009 | "Events counted multiple times" | Network and Test Events: one Purchase per opening of the thank-you page, each in the same second as a PageView | The page sends on every opening | `SEND_ONCE`: the page keeps a list of orders already sent and sends each order once | 1008: store 1 vs Meta 3 (three Purchases in Network and Test Events). 1009: store 1 vs Meta 1 (the two reloads brought PageViews only). Seen live; no screenshot kept |
| 3 Unpaid | 1010, 1011 | "Unpaid pay-later checkouts counted as purchases" | Test Events: a browser Purchase for a pending order; the script printed "pending: held back" | The page sends before payment; the server waits for a paid status. The two roads follow different rules | `PAID_ONLY`: the page stays quiet until paid; the server sends when the payment clears (`--paid-now`) | 1010: paid 0 vs Meta 1. 1011: nothing from the page, one Purchase from the server once paid. `proof/run3-1010-before.png`, `proof/run3-1012-after.png` |
| 4 Weak match | 1013 | "Low EMQ, low fbc" | The server message for 1013: email and `fbp`, no `fbc` | The visit landed without `fbclid`, so the pixel wrote no `_fbc` | Keep `fbclid` to the landing page, or save it at landing and build `fbc` on the server | Count right (store 1 vs Meta 1; browser and server copies, server "Deduplicated" by event ID), match weaker. Seen live; no screenshot kept |
| 5 Silent server | (all) | "CAPI events dropped to almost zero" | Events Manager, Diagnostics tab | The server road sends fewer Purchases than the pixel | Watch server vs browser volume; repair the sender (token, buyer data) | "Your server is sending 2 fewer events than pixel in the last 7 days." `proof/diagnostics-coverage-warning.png` |

### Numbers check: paid orders vs Purchases Meta received

| | Orders | Paid orders | Purchases at Meta |
|---|---|---|---|
| Before the fixes | 1007, 1008, 1010 | 2 | 6 |
| After the fixes | 1009, 1011, 1013 | 3 | 3 sent |

**Note on "sent":** Meta marked the server Purchases for 1011 and 1012 "Deduplicated" even though the page never sent them. The `fbp` backup matched them with an earlier browser order from the same lab browser. One test browser placed many orders, and real buyers rarely do. Still, it means Meta may have counted them as copies rather than new purchases. In a client's account, read Meta's deduplication numbers next to the store's order list before trusting either.

### What the lab taught (for audits)
- DevTools Network shows what really left the browser. Test Events can show a pair twice, and it hides server events sent with an old test code.
- The event ID is not Meta's only matcher. The `fbp` backup works only when the browser copy arrives first, and it can match two different orders from the same browser.
- Two browser copies are never collapsed. A reloaded thank-you page, or a second sender (an app plus a custom pixel, an old GTM tag), always over-counts.
- The browser adds the visitor's IP automatically. The server must add it itself.
- Find who writes the purchase message first, then put the guard there.
