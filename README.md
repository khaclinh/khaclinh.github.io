# Personal Scientific Homepage

Source of [khaclinh.github.io](https://khaclinh.github.io), built with Jekyll and the
[al-folio](https://github.com/alshedivat/al-folio) theme.

## Where things live

| What                                                                                                                        | File / folder                                                  |
| --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Name, URL, site settings                                                                                                    | `_config.yml`                                                  |
| Home page (bio, photo, selected papers, news, latest posts)                                                                 | `_pages/about.md`, photo in `assets/img/prof_pic.jpg`          |
| CV page (experience, education, supervision, awards, ...)                                                                   | `_data/cv.yml`                                                 |
| Social / contact links                                                                                                      | `_data/socials.yml`                                            |
| Publications (BibTeX; `selected={true}` shows on home page, `status={submitted}` lists it under "Manuscripts under review") | `_bibliography/papers.bib`, venue badges in `_data/venues.yml` |
| News / short updates                                                                                                        | `_news/YYYY-MM-DD-title.md`                                    |
| Stories / blog posts                                                                                                        | `_posts/YYYY-MM-DD-title.md`                                   |
| Images, videos, data, PDFs                                                                                                  | `assets/img/`, `assets/video/`, `assets/pdf/`                  |

`_posts/2026-01-02-videos-and-charts.md` is a template showing how to embed videos, interactive
charts (Plotly, including one drawn from `data.json`), and math. More examples (Plotly, ECharts, Jupyter notebooks,
diagrams, galleries, ...) are in the [al-folio sample posts](https://github.com/alshedivat/al-folio/tree/main/_posts).

## Deployment

Every push to `main` runs the **Deploy site** GitHub Action (`.github/workflows/deploy.yml`), which
builds the site and publishes it to GitHub Pages. One-time setup on GitHub:

- **Settings → Pages → Build and deployment → Source**: select **GitHub Actions**.

Do not use "Deploy from a branch": GitHub's built-in Jekyll build cannot load the al-folio theme gems
and fails with `The al_folio_core theme could not be found`.

## Local preview

```bash
docker compose pull
docker compose up
```

Then open <http://localhost:8080>. See `docs/INSTALL.md` for other options.
