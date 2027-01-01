# freedomincluded.org

Source for [freedomincluded.org](https://freedomincluded.org), the Freedom Included LLC website. Its main job is to point to [fiefd.com](https://fiefd.com) ([`frdminc/fiefd`](https://github.com/frdminc/fiefd)); it also carries a short history of Freedom Included.

- `site/` is plain HTML and CSS with no JavaScript. [`.github/workflows/pages.yml`](.github/workflows/pages.yml) deploys it to GitHub Pages on pushes to `main` that touch `site/**`.
- DNS for the bare domain and `www` is managed in Cloudflare; the site itself is served by GitHub Pages.
- `site/logo.svg` is the Freedom Included logo redrawn as vector paths, using outlines of the GNU FreeMono typeface so it renders the same everywhere.

## Pages

| Path | File | Contents |
| --- | --- | --- |
| [`/`](https://freedomincluded.org/) | `site/index.html` | Home page: Freedom Included, link to fiefd.com, and the history section |
| [`/grants/`](https://freedomincluded.org/grants/) | `site/grants/index.html` | Contributor grants, draft / proposed v0.2 (not linked from the homepage) |
| [`/angels/`](https://freedomincluded.org/angels/) | `site/angels/index.html` | Angel investors (not linked from the homepage) |
| [`/loongson/`](https://freedomincluded.org/loongson/) | `site/loongson/index.html` | Spare Lemote Yeeloong laptops, community interest check (not linked from the homepage) |
| [`/sms/`](https://freedomincluded.org/sms/) | `site/sms/index.html` | SMS messaging, privacy policy, and terms (not linked from the homepage) |
| [`/unlinked/`](https://freedomincluded.org/unlinked/) | `site/unlinked/index.html` | Index of pages that are not linked from the homepage (itself not linked from the homepage) |
| — | `site/.well-known/matrix/client`, `site/.well-known/matrix/server` | Matrix client and server discovery for `matrix.freedomincluded.org` |
| — | `site/404.html` | Not-found page |

### `/unlinked/` maintenance

Whenever a page that is not linked from the homepage is added, renamed, or removed under `site/`, update `site/unlinked/index.html` in the same pull request so that it lists every otherwise-unlinked page. `/unlinked/` itself stays unlinked from the homepage.

## Preview locally

```sh
python3 -m http.server -d site 8000
```

## Licensing

Site content is GPL-3.0-or-later. The two photos of Richard Stallman are CC BY-SA 3.0 by their photographers (credited on the page), and the 2009 FSF staff photo is not under a free license. See [`REUSE.toml`](REUSE.toml) and [`LICENSES/`](LICENSES/).
