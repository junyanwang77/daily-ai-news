# CLAUDE.md

This repository contains the public Daily AI News website and archives. See [README.md](README.md) for the current maintenance workflow.

- Use `python3 -m http.server 8000` for local previews.
- `python3 validate_briefing.py YYYY-MM-DD` and `python3 make_html.py YYYY-MM-DD` operate on local drafts.
- Maintainers review and approve each issue before publication. An approved edition updates the six briefing files and derives `latest.json` for that edition's mobile archive.
- Treat published briefs and archives as read-only unless the maintainer explicitly authorizes a correction.
- The legacy `publish.sh` entry ends with an error. The historical subscription script supports explicit drafts and status inspection.
