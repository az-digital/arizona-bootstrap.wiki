Based on our previous work in [preparing for AZBS 5.1](https://github.com/az-digital/arizona-bootstrap/pull/1912).

1. Rename `/site/content/docs/5.0/` to `/site/content/docs/5.1`. This will trigger an enormous number of files changes in the docs site but this is expected.
2. Many of the markdown files in the `/site/content/docs/5.1/` directory contain an "aliases" section at the top of the file. These aliases have a hard-coded copy of the version number changed in #1. Mass update these aliases so they reference the new path and version number. For example, `"/docs/5.0/components/"` becomes `"/docs/5.1/components/"`.
3. Rename `/site/static/docs/5.0/assets` to `/site/static/docs/5.1/assets`.
4. In `package.json`, change `"config": { "version_short": "5.0" }` to `"config": { "version_short": "5.1" }`.