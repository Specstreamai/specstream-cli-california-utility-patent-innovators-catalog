# California Utility Patent Innovators Catalog v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Patent Innovators and Assignees v2 Directory** (16,852,208 total rows across global patent innovator and assignee lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "California Utility Patent Innovators Catalog v2"
```

## Sample Schema

Columns: `title`, `ip_type`, `identifier`, `owner`, `ip_class`, `entity_cat`, `location`, `status`, `year`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-patent-innovator-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
