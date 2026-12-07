# Spanish Industrial, Retail and Logistics Empresas List GitHub CLI 2026 Wave 42 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Spanish Sociedad Anonima and SL Empresas Directory** (3,054,282 total rows across native Spanish commercial companies and corporate registry directories on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=es-empresas-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Spanish Industrial, Retail and Logistics Empresas List GitHub CLI 2026 Wave 42"
```

## Sample Schema

Columns: `name`, `tax_id`, `country`, `province`, `city`, `legal_form`, `status`, `reg_year`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/es-empresas-lists
* Browse the complete family catalog: https://specstream.ai/data/es-empresas-lists
* Pricing comparison (Kompass Europages Alternative DE FR ES Lists 2026): https://specstream.ai/kompass-europages-alternative-de-fr-es-lists-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
