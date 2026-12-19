# Turtlelime Daily Tools — Currency, Weather & Dictionary

Three free tools in one page (`index.html`, tabbed), in the Turtlelime cream/lime template.
No API key, no sign-up, no server — everything runs in the browser and calls free public APIs.

## Tools & APIs (verified live 19 December 2026)

1. **Currency Converter** — [Frankfurter](https://frankfurter.dev) (`api.frankfurter.dev/v1/latest`),
   European Central Bank reference rates, updated daily. No key. CORS: `access-control-allow-origin: *`.
   Verified: `latest?amount=100&from=USD&to=INR` → `{"amount":100,"base":"USD","date":"2026-12-18","rates":{"INR":9231}}`.
   Note: old `api.frankfurter.app` 301-redirects to the new domain; the page uses the new domain directly.
   Limits: ECB publishes ~30 currencies (no AED/SAR etc. in ECB list — see NOTICE); rates are
   reference rates, not bank/exchange-shop rates. Free, no published hard quota; fair use.
2. **Weather Checker** — [Open-Meteo](https://open-meteo.com) geocoding + forecast APIs. No key for
   non-commercial use. CORS open (`*`). Verified: geocoding "Anand" → Gujarat, India;
   forecast returned current 20.1°C etc. Free tier fair-use limit ~10,000 calls/day per IP;
   data CC BY 4.0, attribution in footer/NOTICE. Commercial use needs Open-Meteo's paid plan.
3. **English Dictionary** — [Free Dictionary API](https://dictionaryapi.dev)
   (`api.dictionaryapi.dev/api/v2/entries/en/<word>`). No key. CORS open (`*`).
   Verified: "logo" returned phonetic + meanings. English only; unknown words return 404
   (page shows a friendly message). Free, fair use.

## Run / test

```sh
cd ~/workspace/turtlelime/daily-tools && python3 -m http.server 8766
# open http://localhost:8766/ — try each tab
```

Needs internet (live API data) — not an offline tool.

## Publish (after Tirth approves)

Create public repo `turtlelime/daily-tools`, push this folder, enable GitHub Pages (main/root)
→ https://turtlelime.github.io/daily-tools/ — then verify each tab live, add to the tools
index, and show Tirth the post design first (caption with working link + only the 5 signature hashtags).

## Limits (honest)

- Currency dropdown is trimmed to the ECB set (31 currencies); AED/SAR/KWD etc. are not
  in ECB rates, so they are not offered.
- Weather free tier is non-commercial; if the tool page later carries ads/heavy traffic,
  check Open-Meteo terms again.
- Dictionary covers English words only.
