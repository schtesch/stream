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
`_site/`; Git ignores this output.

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

## Publishing settings

In **Settings → Pages**, use **GitHub Actions** as the publishing source and
keep the custom domain `stream.methods-research.org`. The workflow in
`.github/workflows/site.yml` publishes `_site/`.

GitHub's Pages settings control the custom domain for this workflow.
`docs/CNAME` is left from the previous branch-based setup and does not
control Actions deployments. Do not commit generated HTML or run
`quarto publish gh-pages` for this repository.
