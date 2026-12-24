# AGENTS.md

Repository instructions for the Xnhyacinth.github.io academic homepage.

## Layout

- `index.html`, `404.html`: homepage and error page.
- `assets/`, `css/`, `js/`: shared media, CV PDFs, styles, and scripts.
- `data/`: publication and project metadata (`publications.json`, `projects.json`).
- `projects/`, `publications/`, `awards/`, `pages/`: static pages and project homepages.
- `scripts/preview.py`: local static preview server.
- `sitemap.xml`, `robots.txt`: search engine discovery metadata.

## Local preview and checks

- Preview with `python3 scripts/preview.py --bind 127.0.0.1 --port 8765` (Python 3.10+).
- Review changes locally before pushing; pushing `main` triggers the GitHub Pages workflow.
- Validate edited metadata with `python3 -m json.tool data/publications.json` (and `data/projects.json`).
- Keep pages static and use relative links for internal pages and site assets; verify that
  referenced resources exist.
- Keep public content concise and free of private, internal, or unnecessary personal information.

## Conventions

- Keep changes focused and accurate; preserve the existing page structure and visual style.
- CV PDFs are deployment copies; keep them synchronized with their editable sources rather
  than editing PDF text directly.
- Do not commit caches, temporary files, local configuration, session data, secrets, or credentials.
- Publishing may trigger an automatic deployment; verify the live result after the build completes.
