# Title Index

A structured index of theme and soundtrack titles, with references to third-party web pages and files.

This repository contains text metadata only: titles, identifiers and URLs. It does not host, store or distribute the linked content.

## Files

| File | Contents |
|---|---|
| `all.json` | All entries in one file |
| `shards/*.json` | The same entries, split by first character (`0-9`, `a` to `z`) |
| `index.json` | List of the shard files, with the total count |

## Data format

```json
{
  "slug": "Example_Title",
  "title": "Example Title",
  "year": null,
  "ids": {},
  "sources": [
    {
      "provider": "example",
      "format": "...",
      "url": "https://example.com/file",
      "page": "https://example.com/page",
      "verified_at": "2026-01-01"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `slug` | Unique identifier for the entry |
| `title` | Name of the entry |
| `year` | Year, or `null` if not recorded |
| `ids` | External identifiers, if recorded |
| `sources` | One or more third-party references |
| `provider` | Short name of the linked site |
| `format` | File format of the linked file |
| `url` | Address of the linked file |
| `page` | Address of the related web page |
| `verified_at` | Date recorded for the reference. It does not indicate copyright or licensing status. |

## Usage

```python
import json

with open("all.json", encoding="utf-8") as f:
    entries = json.load(f)["entries"]

for entry in entries[:10]:
    print(entry["title"], entry["sources"][0]["page"])
```

## Contributions

Corrections and additions are welcome. Submit only references to content that you believe is lawfully available, and follow the terms of the site you reference. Apply each change to both the shard file and `all.json`, and update `count` when the number of entries changes.

## Notice

- **Third-party content.** Linked sites are operated by others. This project does not control them and is not responsible for their content, accuracy or availability.
- **Rights.** All works, names and trademarks belong to their respective owners. Names are used only for identification. Nothing here grants a license to any linked content.
- **Status of links.** References have not been reviewed for copyright or licensing status. Inclusion does not mean that content is authorized, licensed or free to use.
- **No affiliation.** This project is independent and non-commercial. It is not affiliated with, sponsored by or endorsed by any linked site or rights holder.
- **Use.** Users are responsible for complying with applicable law and the terms of any linked site.
- **No warranty.** The data is provided "as is", without warranty of any kind.

## Corrections and removal

To request a correction or removal, open an issue that includes:

1. The title or `slug` of each entry
2. The URL concerned
3. The reason for the request, and your connection to the work or site

Please do not include private information, because issues may be public.
