# The state of UAE interior firm websites, 2026

Open data from a study of **5,499 interior design, fit-out and joinery firms on Google Maps in the United Arab Emirates**, and the **3,169 websites** they list, read on 30 November 2026 the way ChatGPT, Claude and Perplexity read pages: without running JavaScript.

The full write-up, with charts, the method and what it means for a firm: **[fairhewn.com/research/uae-interior-websites-2026](https://fairhewn.com/research/uae-interior-websites-2026/)** (also in [Arabic](https://fairhewn.com/ar/research/uae-interior-websites-2026/)).

## Key findings

| Finding | Share | Count |
|---|---|---|
| Firms whose Google listing has a website of their own | 60.3% | 3,316 of 5,499 |
| Listed websites that didn't open, or turned an automated reader away | 17.6% | 557 of 3,169 |
| Working sites with a WhatsApp link a crawler can see | 41.4% | 1,082 of 2,612 |
| Working sites with any Arabic (on the page or one link away) | 13.2% | 344 of 2,612 |
| Working sites almost empty to AI crawlers (under 80 words without JavaScript) | 10.1% | 265 of 2,612 |
| Working sites whose structured data describes the business | 48.5% | 1,268 of 2,612 |
| Working sites that pass all 11 checks | 0.3% | 8 of 2,612 |
| Firms with no Google reviews at all | 22.5% | 1,239 of 5,499 |

The median working site passes **7 of 11** checks.

## Files

| File | What's in it |
|---|---|
| [`data/uae-interior-websites-2026.json`](data/uae-interior-websites-2026.json) | Every total, as published on fairhewn.com (`https://fairhewn.com/data/uae-interior-websites-2026.json`) |
| [`data/summary.csv`](data/summary.csv) | The same totals, one measure per row: `section, key, measure, n, of, pct` |
| [`data/by-emirate.csv`](data/by-emirate.csv) | The seven emirates side by side: firms, the share with a website, sites read, and the Arabic, WhatsApp and HTTPS shares |

Only totals are published. No firm is named, and the per-firm data stays private.

## Method

- **Who:** every place on Google Maps whose main category is interior design, decoration, fit-out, interior construction or joinery (in English or Arabic), found by sweeps of all seven emirates between 26 October and 16 November 2026: 5,499 firms after removing duplicates.
- **Websites:** the website each listing gives. Instagram, Facebook, WhatsApp and similar links count as no website of their own. Firms sharing one website count once: 3,169 websites.
- **When:** every website was read on 30 November 2026.
- **How:** the home page only, fetched once without running JavaScript, with the open-source checker [`can-ai-read-your-website`](https://github.com/fairhewn/can-ai-read-your-website); plus its `robots.txt`, and whether `http://` forwards to `https://`.
- **What counts:** WhatsApp, phone and Google Maps mean a link in the page's HTML. Arabic means Arabic text on the home page, or a link to an Arabic version.
- **Limits:** firms with no Google Maps listing aren't included, and Maps shows firms by its own search. A site that turns away automated readers may still open for people. The emirate comes from each listing's address, or its map pin.

## How to cite

> Fairhewn, "The state of UAE interior firm websites, 2026", 5,499 firms on Google Maps, websites read 30 November 2026. https://fairhewn.com/research/uae-interior-websites-2026/

GitHub's *Cite this repository* button gives the same in APA and BibTeX (from [`CITATION.cff`](CITATION.cff)).

## Licence

The data is licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**: use it for anything, including commercially, with credit and a link to the study. The full licence text is in [`LICENSE`](LICENSE).

The data (`data/`) and this README are © 2026 Fairhewn Web Design (https://fairhewn.com). The credit we ask for:

> Fairhewn, "The state of UAE interior firm websites, 2026". https://fairhewn.com/research/uae-interior-websites-2026/

## Who made this

**[Fairhewn Web Design](https://fairhewn.com/fairhewn/)** (Fairhewn, spelled F-A-I-R-H-E-W-N; not Fairhaven) is a web design and business systems studio in Dubai, UAE. It builds websites in English and Arabic for interior design, fit-out and joinery firms, sets them up for Google and AI search, and builds [business systems](https://fairhewn.com/services/business-systems/) such as CRMs and booking. Questions about the data: shalaby@fairhewn.com.
