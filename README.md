# kevinangers.github.io

Personal site, built with Jekyll and deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`.

## Editing

| To change | Edit |
| --- | --- |
| Name, tagline, header links | `_config.yml` |
| About text, profile photo | `index.md` |
| News | `_data/news.yml` |
| Publications | `_publications/*.md` |
| Research and experience | `_experience/*.md` |
| Projects | `_projects/*.md` |
| Education | `_education/*.md` |
| Colors, fonts, spacing, thumbnail shapes | `assets/css/main.css` (variables at the top) |
| Page structure | `_layouts/home.html`, `_includes/entry.html` |

Each publication, experience or project is one Markdown file with front matter like this:

```yaml
---
title: Project name            # Markdown allowed (*italics*, [links](...))
subtitle: Course or context    # optional
authors: A, B, Kevin Angers    # publications only; your name is bolded
venue: Conference name         # publications only, optional
venue_url: https://...         # optional, links the venue name
featured:                      # optional, shown as small tags (workshops, awards)
  - label: CoRL 2026 Workshop on ...
    url: https://...
year: 2025                     # publications only
image: /assets/img/demo.gif    # cropped to a square; .mp4 plays as a silent loop
image_position: center top     # optional, which part of a cropped image to keep
description: One paragraph.
links:                         # optional; a "Project page" link also makes a publication's title clickable
  - label: Code
    url: https://github.com/...
order: 1                       # lower numbers appear first
hidden: true                   # optional, hides the entry
in_preparation: true           # publications only; lists it as text under "In preparation"
---
```

Put images in `assets/img/` and PDFs in `assets/pdf/`.

## Running locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
