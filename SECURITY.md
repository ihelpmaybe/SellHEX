# Security

## Public face

- Static GitHub Pages site: https://ihelpmaybe.github.io/SellHEX/
- Client-side coach UI only (School / Field / Gym). No wallet connect, no signing, no private keys, no `.env`.
- Optional tip jar uses the hub’s signed `donate.json` (public tip address only).

## Service worker

- Production builds may register a pocket cache for offline Field use.
- The worker does **not** call `skipWaiting` or force-claim clients on install. A new shell activates on the next visit.

## Reporting

Open a private security advisory on [ihelpmaybe/SellHEX](https://github.com/ihelpmaybe/SellHEX), or contact the maintainer listed on the org profile.
