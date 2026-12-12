# Elliot Reich

I build public-interest products that make complex systems usable — especially civic workflows, public-data products, and evidence-rich tools.

[Website](https://elliotreich.com) · [Writing](https://elliotreich.com/#writing)

## Selected work

The case studies explain how each product works and what visitors can verify. The production repositories are private.

### City Ledger — provenance-first NYC building intelligence
Enter any NYC address → resolves to tax lot / building identity (BBL/BIN) → physical attributes, construction signals, civic context, ownership evidence, and a cross-source timeline with explicit provenance and ambiguity warnings.

- **Live:** [elliotreich.com/ledger](https://elliotreich.com/ledger/)
- **Case study:** [`city-ledger-public`](https://github.com/elliotreich/city-ledger-public) — address-first design, why BBL-over-BIN, source provenance
- **Stack:** TypeScript, Vite, Cloudflare Worker, NYC open data

### Civic Bridge — your voice, routed to Congress with an honest receipt
Write once to your House member and both senators. The receipt distinguishes confirmed submissions from messages you still need to finish on an office’s website.

- **Live:** [myposition.us](https://myposition.us)
- **Case study:** [`myposition.us-public`](https://github.com/elliotreich/myposition.us-public)
- **Stack:** Python, FastAPI, Cloudflare, official contact forms

### NYC Bridge — to City Hall
Enter a New York City address, review the matched Council office and confirm by email before the message goes out.

- **Live:** [tellcityhall.nyc](https://tellcityhall.nyc)
- **Case study:** [`tellcityhall.nyc-public`](https://github.com/elliotreich/tellcityhall.nyc-public)
- **Stack:** Cloudflare Pages and Workers

### myfree.nyc — what free NYC resources exist and what to bring
Directory of free museum access, family resources, and city programs.

- **Live:** [myfree.nyc](https://myfree.nyc)
- **Case study:** [`myfree.nyc-public`](https://github.com/elliotreich/myfree.nyc-public)
- **Stack:** TypeScript, Next.js, Cloudflare Pages

### Access OS — checking provider availability
Compare directory listings with recent reports for a specific insurance plan. Conflicting reports lower confidence, and the score cannot guarantee an appointment.

- **Case study:** [`access-os-public`](https://github.com/elliotreich/access-os-public)
- **Stack:** TypeScript, Next.js
- **Status:** Private research. The case study is the public surface.

### myRights — police encounters and public records in NYC
Find guidance for [after an encounter](https://myrights.nyc/after/) and [search public records](https://myrights.nyc/records/). The data pipeline preserves sources and flags uncertain identity matches.

- **Live:** [myrights.nyc](https://myrights.nyc) · [api.myrights.nyc](https://api.myrights.nyc)
- **Case study:** [`myrights.nyc-public`](https://github.com/elliotreich/myrights.nyc-public)
- **Stack:** Python, public-data bulk + read API

## How I build

- Translate policy / institutional complexity into usable workflows
- Preserve provenance, uncertainty, and source boundaries — don’t hide them
- Design systems that degrade honestly when data or providers fail
- Ship across TypeScript, Python, Swift, Cloudflare, and public-data APIs — local-first where it matters

## Public code

- **Native macOS / Swift:** [`openchord`](https://github.com/elliotreich/openchord) (MusicKit companion, 7 tests), [`musicshuffle-macos`](https://github.com/elliotreich/musicshuffle-macos) (shuffle wheel + WidgetKit), [`tack`](https://github.com/elliotreich/tack) (Vision + OCR whiteboard, Swift 6), [`libby-mac`](https://github.com/elliotreich/libby-mac) (Libby wrapper)
- **Tools:** [`twofa`](https://github.com/elliotreich/twofa) (Messages DB + clipboard), [`randomizer`](https://github.com/elliotreich/randomizer) (menu bar + WidgetKit randomizer)

## Source boundaries

Some production repositories remain private because they involve live infrastructure, operational workflows, sensitive data, or personal archives. The public case studies above document the product, architecture, decisions, and verifiable evidence without claiming private production source is open source. If you want to verify, start with the live product link — not a README claim.

## Contact

Via [elliotreich.com](https://elliotreich.com) — or open an issue in the relevant case-study repo.
