# al-folio migration

- Date: 2026-10-12
- Original commit: `9292406d7d3281a9449335440df34e6fbfadb08e`
- Template: `https://github.com/alshedivat/al-folio`
- Template commit: `ba1c8104a2f39c76ebc2fa9da1b02c66b75ea855`
- Backup tag: `backup/pre-al-folio-20261012`
- Working branch: `site/al-folio`
- A complete Git bundle is also saved outside this repository in `../personal-web/backups/BHbean.github.io-before-al-folio-20261012.bundle`.

Initially, only the old root `index.html` was replaced and the legacy blog was preserved. On 2026-10-13, the owner requested complete removal of the blog, including archives. The generated Hexo directories (`2024/`, `archives/`, `css/`, `images/`, `js/`, `lib/`) and `_pages/blog.md` were removed after creating and verifying a separate recovery archive in `../personal-web/backups/`. Old article and archive URLs now return 404 locally.
The original homepage remains available in Git at the backup tag. The old blog is generated Hexo 7.1.1 output, not its Markdown source.

Sample personal records, papers, posts, and projects were removed. The al-folio layout and dependencies are retained without local runtime overrides.
Only the site deployment workflow is retained. Upstream release, Docker publishing, scheduled updates, and maintenance workflows were removed.

No push or GitHub Pages settings changes are part of this local migration.
