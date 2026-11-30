# Library Management

Two independent implementations of a small library system, kept deliberately
separate because they store data in different places:

| File | Storage | How you run it |
|---|---|---|
| `library_management.py` | A local binary `library_records.dat` (Python `pickle`) | `python3 library_management.py` — numbered text menu |
| `index.html` | Browser `localStorage` | Open the file in a browser — no server or build step |

Both cover the same operations: adding a book, searching, issuing, returning,
deleting and viewing records. The Python version is a CLI with a numeric menu;
the HTML version is a form-driven UI ("LMS — Bugatti Edition").

They do not share a database — the same record added in one is not visible in the
other. That separation is intentional, not a bug.

## Usage

Python CLI:

```bash
python3 library_management.py
# then choose from the numbered menu
```

Browser version: open `index.html` directly.

## Notes

An early teaching project: no third-party dependencies, no build step, and no
authentication or concurrency handling. Records are per-user and local only.
