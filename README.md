# Ministry Atlas

Field guides and pathways for ministry at Our Redeemer Lutheran Church, Madison, WI.

A Jekyll site built with stock Bootstrap 5 — no plugins, no custom JavaScript frameworks, GitHub Pages compatible.

## Quick Start

```bash
bundle install
bundle exec jekyll serve
```

Visit `http://localhost:4000` to view the site.

## Project Structure

```
├── _config.yml                 # Jekyll config: collections, permalinks, defaults
├── _data/
│   ├── site.yml                # Site-wide metadata (org name, links, icons)
│   └── guides/
│       ├── connect.yml         # Connect guide: sections + chapter ordering
│       └── groups-guidebook.yml
├── _guides/                    # Jekyll collection (output: true)
│   ├── connect/                # One subfolder per guide
│   │   ├── 01-the-pathway.md   # Chapter files with minimal front matter
│   │   └── ...
│   └── groups-guidebook/
│       ├── 01-what-are-groups.md
│       └── ...
├── _layouts/
│   ├── default.html            # HTML skeleton, Bootstrap CDN, color mode
│   ├── chapter.html            # Chapter page: content + sidebar TOC + nav
│   ├── guide-home.html         # Guide landing page: hero + full TOC
│   └── pathway.html            # Pathway page (curated cross-guide sequences)
├── _includes/
│   ├── site-header.html        # Logo + nav links
│   ├── site-footer.html        # Multi-column footer
│   ├── guide-toc.html          # Table of contents (sidebar + landing page)
│   ├── chapter-nav.html        # Previous/next chapter links
│   ├── breadcrumb.html         # Breadcrumb navigation
│   ├── first-chapter.html      # Finds first chapter with a markdown file
│   └── color-mode-toggle.html  # Light/dark/auto theme switcher
├── assets/
│   ├── css/custom.css          # Bootstrap CSS variable overrides (ORLC colors)
│   └── js/color-mode.js        # Theme toggle logic
├── guides/
│   ├── index.md                # /guides/ — lists all field guides
│   ├── connect.md              # /guides/connect/ — Connect landing page
│   └── groups-guidebook.md     # /guides/groups-guidebook/ — Groups landing page
├── pathways/
│   └── index.md                # /pathways/ — lists all pathways
├── index.md                    # Homepage
├── colophon.md                 # /colophon/
├── 404.html                    # Error page
└── robots.txt
```

## How It Works

### Adding a New Guide

1. Create a data file at `_data/guides/<slug>.yml`:

   ```yaml
   title: "Guide Name"
   subtitle: "A short description"
   slug: "<slug>"
   cover_icon: "bi-icon-name"

   sections:
     - title: "Section Name"
       chapters:
         - slug: "chapter-slug"
           title: "Chapter Title"
   ```

2. Create a folder `_guides/<slug>/` with chapter markdown files:

   ```
   _guides/<slug>/01-chapter-slug.md
   ```

   Each chapter needs only:

   ```yaml
   ---
   guide: <slug>
   ---
   ```

3. Create a landing page at `guides/<slug>.md`:

   ```yaml
   ---
   layout: guide-home
   guide: <slug>
   title: "Guide Name"
   permalink: /guides/<slug>/
   ---
   ```

The templates handle everything else — TOC generation, chapter numbering, prev/next navigation, and sidebar highlighting all come from the data file.

### Key Conventions

- **Chapter ordering** is defined in the data file, not by filename. Filenames use numeric prefixes (`01-`, `02-`) for filesystem sorting only.
- **URLs use `slug`**, not filenames. Changing a filename won't break links.
- **Only chapters with markdown files appear** in the TOC and navigation. You can list future chapters in the data file before writing them.
- **Layouts are set by collection defaults** in `_config.yml`. Don't add `layout:` to chapter front matter.

### Customization

- **Colors**: Override Bootstrap CSS variables in `assets/css/custom.css`
- **Icons**: Site-wide icon classes are in `_data/site.yml`
- **Organization info**: Name, links, and location are in `_data/site.yml`
- **Dark mode**: Built-in light/dark/auto toggle using Bootstrap 5.3 color modes

## Dependencies

- Jekyll (via `github-pages` gem)
- Bootstrap 5.3 (CDN)
- Bootstrap Icons (CDN)
- No Jekyll plugins required
