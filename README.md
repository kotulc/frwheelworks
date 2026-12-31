# Front Range Wheel Works

The site of a mountain bike wheel shop in Golden, Colorado: https://kotulc.github.io/frwheelworks/

It was a WordPress site from 2020 to 2023. It is now a folder of Markdown built with
[MndSite](https://kotulc.github.io/mndsite/), and a member of [Kotulc](https://kotulc.github.io/), which has one search over
all its sites. [How it was converted, before and after](https://kotulc.github.io/gallery/conversions/frwheelworks/).

| Path | Holds |
|---|---|
| `docs/` | The pages, the posts by year, and the pictures |
| `site/` | The shop's own look: a stylesheet, its font and its marks |
| `mndsite.yaml` | Settings |
| `screenshots/`, `wordpress/` | The old site, and its export |

## Run it

With [MndSite](https://github.com/kotulc/mndsite) beside this folder:

```bash
node ../mndsite/scripts/cli.js dev
```

A push to `main` publishes it.
