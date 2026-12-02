# bopardikarsoham.github.io

Personal academic site (Jekyll, built automatically by GitHub Pages).

## Updating content — no HTML needed
| What | File |
|---|---|
| Name, email, profile links, photo, CV path | `_config.yml` (`author:` block) |
| Publications | `_data/publications.yml` (`type`: published / preprint / in-preparation) |
| Projects | `_data/projects.yml` (add `figure: /assets/img/x.png` and `caption:` for figures) |
| News | `_data/news.yml` (newest first) |
| Research experience | `_data/experience.yml` |
| Education | `_data/education.yml` |
| About text / interests | `index.html` |

Put your photo in `assets/img/` and your CV at `assets/files/cv.pdf`.

## Preview locally (optional)
    gem install bundler jekyll && jekyll serve   # then open http://localhost:4000
