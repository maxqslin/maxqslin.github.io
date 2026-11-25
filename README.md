# maxqslin.github.io

Source for [maxqslin.github.io](https://maxqslin.github.io/), built with the
[AcademicPages](https://github.com/academicpages/academicpages.github.io) Jekyll
template (a fork of [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes)).

Every push to `main` builds and deploys the site through
`.github/workflows/jekyll.yml`. In the repository settings, **Pages → Build and
deployment → Source** must be set to **GitHub Actions**.

## Where things live

| To change…                              | Edit                                   |
| --------------------------------------- | -------------------------------------- |
| About Me text, page sections            | `_pages/about.md`                      |
| Publications and preprints              | `_data/papers.yml`                     |
| Sidebar (photo, title, links)           | `author:` block in `_config.yml`       |
| Tabs in the top bar                     | `_data/navigation.yml`                 |
| Colors, fonts, widths, photo style      | `_sass/_custom.scss`                   |
| Profile photo                           | `images/mql.jpg`                       |

## Adding a paper

Add an entry at the top of `_data/papers.yml`, newest first:

```yaml
- title: "Paper Title"
  url: https://arxiv.org/abs/xxxx.xxxxx
  authors:
    - Max Qiushi Lin
    - Coauthor Name
  venues:
    - name: ICML
      year: 2027
```

Each entry is shown as the linked title, the author list (your name is bolded
automatically), and one line per venue.

| Field     | Notes                                                                 |
| --------- | --------------------------------------------------------------------- |
| `title`   | Required.                                                             |
| `url`     | Link for the title, e.g. arXiv. Without it the title is plain text.   |
| `authors` | Add `*` after a name to mark equal contribution.                      |
| `venues`  | `name` and `year`; use `Preprint` for unpublished work. For a workshop, add `host` (e.g. `host: NeurIPS`) to get "*Workshop Name*, NeurIPS 2025." |
| `links`   | Optional list of `label` and `url`, shown as `[code]`, `[slides]`, etc. after the venue. |
| `note`    | Optional short text in bold after the venue, e.g. `Oral presentation`. |

## Adding a News section

Add a section to `_pages/about.md`, one paragraph per item, newest first:

```markdown
## News

**11/2026:** Paper accepted to NeurIPS 2026.
```

## Adding a tab (Publications, Talks, Teaching, CV)

1. Add the tab to `main` in `_data/navigation.yml`:

   ```yaml
   main:
     - title: "Talks"
       url: /talks/
   ```

2. For Publications, Talks or Teaching, delete the `published: false` line at
   the top of the matching file in `_pages/`, then add entries to the matching
   collection folder (`_publications/`, `_talks/`, `_teaching/`). See the
   AcademicPages template for examples of those files.
3. For a CV, put the PDF at `files/cv.pdf` and use `url: /files/cv.pdf`.

## Sidebar links

Fill in a blank field in the `author:` block of `_config.yml` (for example
`github`, `bluesky`, `linkedin`, `orcid`) and its icon and link appear in the
sidebar.

## Previewing locally

```bash
bundle install
npm install
npm run build:js
bundle exec jekyll serve -l -H localhost
```

`npm run build:js` builds `assets/js/main.min.js`. Then open
http://localhost:4000.
