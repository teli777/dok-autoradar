# AutoRadar 10.1

English · [Polski](README.md)

One page for finding small vans. Open `AutoRadar_10_1.html` in a browser. Nothing has to be installed.

It looks for Fiorino, Nemo, Bipper, and the short L1 versions of Partner, Berlingo, Combo, Doblò, ProAce City, Kangoo, and Citan. It skips the passenger Qubo and the long XL, Maxi, and L2 versions. Price range: 28–33 thousand PLN. Area: all of Poland.

![Start screen](images/autoradar.png)

## How to use it

1. In **Portals**, pick a model and open one portal. Each button opens only that portal.
2. When you find a listing, copy its address and add the van to the **van database**.
3. **Ex-lease** is a set of auction sources. Paste the link of a specific auction, not the front page.
4. **Dealers** come from a spreadsheet. If a dealer has a specific van, add the listing address.
5. In the database you filter: all, new in 24 hours, matching the rules, needs a check, liked, and added by you.
6. A heart marks a van to send. The WhatsApp button opens a ready message. You still confirm the send in WhatsApp. A long list is split into several messages.
7. You can select several vans and build a Google Maps route from them.

## What is saved

Likes, notes, and vans you added stay in this browser. Another phone does not see them. Download a JSON copy before you clear the browser data. Notes next to a heart are not included in the WhatsApp message.

## What the page does not do by itself

The list of specific listings is a snapshot from 12 November 2026, 16:00. The file does not fetch new offers. The “newest first” links open the current portal results. If the seller uses a VAT invoice, ask whether the price is gross. “Accident-free” is the seller’s statement.

Screenshots of the Portals, Ex-lease, and Dealers tabs are still missing.

## Files

- `AutoRadar_10_1.html` — the whole app.
- `salony_male_dostawcze_uzywane.xlsx` — the dealer sheet.
- `LINKI_oferty_14_dni.md` — listings checked on 12 November 2026.
- `AUDYT_AutoRadar_10_1.md` — what changed from the previous version.
