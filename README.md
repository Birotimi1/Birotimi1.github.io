# Birotimi1.github.io

Personal academic website of Babatunde Isaac Rotimi (geophysics & seismology, Columbia University and Lamont-Doherty Earth Observatory), live at
https://birotimi1.github.io. Built with Jekyll from the [Academic Pages](https://github.com/academicpages/academicpages.github.io)
template (MIT), itself based on Minimal Mistakes.

## Where things live

| What | File(s) |
|---|---|
| Site settings, name, sidebar links (Scholar, ORCID, GitHub, LinkedIn) | `_config.yml` |
| Top menu | `_data/navigation.yml` |
| Home page: bio, education, news, contact | `_pages/about.md` |
| Research, Teaching, Code pages | `_pages/research.md`, `_pages/teaching.md`, `_pages/code.md` |
| Publications (one file each) | `_publications/*.md` (`category`: `manuscripts` or `inprep`) |
| Talks and posters (one file each) | `_talks/*.md` |
| Profile photo | `images/Isaac.jpg` |
| CV (PDF) | `files/Babatunde Rotimi Resume_.pdf` |

To add a publication or talk, copy an existing file in `_publications/` or `_talks/` and edit its front matter.

## Build and deploy

GitHub Actions builds and deploys the site on every push to `main` (`.github/workflows/jekyll.yml`). In the repository's
Settings → Pages, **Source must be "GitHub Actions"**.

## Preview locally (macOS)

```bash
brew install ruby node                 # once
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"
bundle install                         # once
npm install && npm run build:js        # builds assets/js/main.min.js
bundle exec jekyll serve -l -H localhost
```

Then open http://localhost:4000.
