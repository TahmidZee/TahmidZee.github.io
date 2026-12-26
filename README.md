# Tahmid Zaman Tahi — Research Portfolio

This repository contains the source for [tahmidzee.github.io](https://tahmidzee.github.io), an academic portfolio built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll starter.

## Content map

- `_pages/` — home, research, publications, projects, CV, and writing
- `_bibliography/papers.bib` — hand-checked publication metadata
- `_projects/` — selected research project pages
- `_news/` — dated announcements shown on the home page
- `_posts/` — research notes and writing beyond research
- `_layouts/home.liquid` — introduction, research highlights, news, service, and contact

## Updating the CV

Export the final CV from Overleaf and replace `assets/pdf/Tahmid_Zaman_Tahi_CV.pdf`. Check the contact details before publishing. The header, homepage, and `/cv/` link to this file. Keep the legacy URL working for existing links.

```bash
cp assets/pdf/Tahmid_Zaman_Tahi_CV.pdf assets/rendercv/rendercv_output/Tahmid_Zaman_Tahi_CV.pdf
cmp assets/pdf/Tahmid_Zaman_Tahi_CV.pdf assets/rendercv/rendercv_output/Tahmid_Zaman_Tahi_CV.pdf
```

Commit both files together. The read-only check in `.github/workflows/render-cv.yml` compares them. The older `_data/cv.yml` is retained for theme compatibility and no longer generates either download.

## Local preview

```bash
docker compose up
```

Open `http://localhost:8080`.

## Publishing

Changes pushed to `main` are built by GitHub Actions and deployed to the `gh-pages` branch. GitHub Pages should be configured to publish from that branch.

## Updating content

1. Edit the relevant Markdown, YAML, or BibTeX source.
2. Run `npm run lint:prettier`.
3. Run `bundle exec jekyll build`.
4. Commit and push to `main`.

Publication and manuscript status must be verified before it is made public. Private repository details should not be added without confirming they are safe to disclose.
