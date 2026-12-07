# BHbean.github.io

Personal academic website based on [al-folio](https://github.com/alshedivat/al-folio).

## Editing

- `_pages/about.md`: biography and profile.
- `_config.yml`: site settings; `url` is `https://bhbean.github.io` and `baseurl` is empty.
- `_data/socials.yml`: contact and profile links.
- `_bibliography/papers.bib`: publications.
- `_data/news.yml`: dated preprint announcements.

The homepage presents the confirmed biography, contact icons, two selected preprints, news, and research/open-source experience. Education is summarized in the biography.
Light/dark mode switching remains enabled.

## Previous blog

The blog navigation, generated Hexo article, archives, and their assets were removed locally at the owner's request on 2026-10-13. They are not served by this site. A verified recovery archive is stored outside this repository in `../personal-web/backups/`, and the original site is also recoverable from `backup/pre-al-folio-20261012`.

## Local preview

On this Mac, the locked dependencies are installed in the ignored `vendor/bundle/` directory and Bundler in `.bundle/bootstrap/`. Start the preview with:

```sh
./bin/preview
```

Visit `http://127.0.0.1:4000/`. Changes to content are rebuilt automatically. Stop with `Ctrl+C`; restart after editing `_config.yml`.

On a fresh checkout, use Ruby 3.3 or newer, run `bundle config set --local path vendor/bundle`, then `bundle install` before `./bin/preview`.
ImageMagick generation is disabled until needed.

## Deployment

The retained `Deploy site` workflow builds pushes to `main` and publishes the generated files to `gh-pages`.
After the first successful workflow, configure GitHub Pages to deploy from `gh-pages` at `/ (root)`.
The local migration branch has not been pushed or deployed.

See [migration notes](MIGRATION.md) and [upstream documentation](README-upstream.md).
