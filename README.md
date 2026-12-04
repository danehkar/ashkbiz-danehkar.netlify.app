# Ashkbiz Danehkar — Academic Profile

Source for [ashkbiz-danehkar.netlify.app](https://ashkbiz-danehkar.netlify.app/), a supplementary academic profile built with Hugo and Wowchemy. The comprehensive academic website is [danehkar.net](https://danehkar.net/).

## Build and preview

Use Hugo **extended 0.80.0** and Go (required for Hugo modules). The Wowchemy module versions are pinned in `go.mod` and `go.sum`. From the repository root:

```sh
hugo server --disableFastRender --i18n-warnings
hugo --gc --minify
```

Netlify builds the `main` branch with the settings in `netlify.toml`. The CMS branch is also `main`. Keep the existing Hugo and Wowchemy versions unless upgrading and testing them together.

## Content

- `content/authors/admin/_index.md`: biography, research interests, education, and profile links.
- `content/home/`: homepage sections, including selected software and conference contributions.
- `content/publication/`: publication pages and individual BibTeX citations.
- `publications.bib`: master bibliography; keep it in sync with publication pages.
- `config/_default/`: site settings and navigation.

The original Wowchemy template is distributed under the license in `LICENSE.md`.
