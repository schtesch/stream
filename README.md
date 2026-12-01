# STREAM website

Source for <https://stream.methods-research.org>.

## Preview and build

Install [Quarto](https://quarto.org/docs/get-started/) 1.9.37, the version used
by GitHub Actions. No R, Python or Node packages are required.

```sh
quarto preview
quarto render
```

Edit `index.qmd` for the page content, `template.html` for the layout and
styles, and `assets/` for images. Quarto writes the generated website to
`docs/`; Git ignores this output.

## Work together

Start each change from the latest `main`, create a branch, and open a pull
request. Ask the other person to review it before merging.

```sh
git switch main
git pull --ff-only
git switch -c describe-your-change
```

GitHub runs the **Build site** check on pull requests. A pull request does
not publish the website. Merging into `main` builds and publishes the site
automatically. You can also run **Build and publish site** manually from the
Actions tab, selecting `main`.

New images currently need an entry in `.gitignore`'s asset allowlist. Check
`git status` to make sure your images are included in the change.

## Publishing

GitHub builds and publishes the site. Every push to `main` runs
`.github/workflows/site.yml`, which renders the site into `docs/` and hands it
to GitHub Pages. If a build fails, the previous version stays online. Do not
commit `docs/` or run `quarto publish gh-pages`.

In **Settings → Pages**:

| Setting | Value |
| --- | --- |
| Source | **GitHub Actions** |
| Custom domain | `stream.methods-research.org` |
| Enforce HTTPS | ticked |

GitHub keeps the custom domain in these settings. The `CNAME` file only
records the hostname.

Cloudflare holds one DNS record for the site: `CNAME` `stream` →
`schtesch.github.io`, set to **DNS only** (grey cloud) so that GitHub can issue
and renew the HTTPS certificate.

## Link check

`.github/workflows/external-links.yml` builds the site and checks every link
on it each Monday. To check after changing links, open the **Actions** tab,
choose **External links** and click **Run workflow**. GitHub pauses scheduled
checks after 60 days without a push; the same page then offers
**Enable workflow**.
