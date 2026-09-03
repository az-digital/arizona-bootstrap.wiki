## Based on our previous work in [preparing for AZBS 5.1](https://github.com/az-digital/arizona-bootstrap/pull/1912).

1. Rename `/site/content/docs/5.0/` to `/site/content/docs/5.1`. This will trigger an enormous number of files changes in the docs site but this is expected.
2. Many of the markdown files in the `/site/content/docs/5.1/` directory contain an "aliases" section at the top of the file. These aliases have a hard-coded copy of the version number changed in #1. Mass update these aliases so they reference the new path and version number. For example, `"/docs/5.0/components/"` becomes `"/docs/5.1/components/"`.
3. Rename `/site/static/docs/5.0/assets` to `/site/static/docs/5.1/assets`.
4. In `package.json`, change `"config": { "version_short": "5.0" }` to `"config": { "version_short": "5.1" }`.

## Notes from making 5.2
1. [Everything](https://github.com/orgs/az-digital/projects/286) was merged into a development branch 5.2.x.
2. We created 5.1.8 from main during the development cycle of 5.2, so the branches had diverged.
  - Because of this, we [merged main into 5.2 via a PR](https://github.com/az-digital/arizona-bootstrap/pull/2298). 5.2 is now up to date with main.
3. We created a local copy of 5.2.x and began [performing operations on the code base](https://github.com/az-digital/arizona-bootstrap/pull/2301) to rename the Bootstrap docs folder structure.
```
git checkout -b prepare_for_5_2
mv site/static/docs/5.1 site/static/docs/5.2
git add site/static/docs/5.2
git rm -r site/static/docs/5.1
git commit -m 'Rename the site/static/docs/5.1 subtree to 5.2.'
mv site/content/docs/5.1 site/content/docs/5.2
git add site/content/docs/5.2
git rm -r site/content/docs/5.1
git commit -m 'Rename the site/content/docs/5.1 subtree to 5.2.'
```
4. To fix the version number references in the docs pages, we attempted to use:
```
find . -path ./node_modules -prune -o -path ./.git -prune -o -path ./dist -prune -o -path ./js/dist -prune -o -path ./_site -prune -o -path ./hugo.yml -prune -o -path ./resources -prune -o -type f ! -name '*.jpg' ! -name '*.png' ! -name '*.svg' -exec sed -i -E 's#docs/5\.1#docs/5.2#g' {} \;
```
5. We updated `version_short` to be `5.2` in `package.json`. We did not update `version` because the release action handles that.
6. We then [merged 5.2.x into main](https://github.com/az-digital/arizona-bootstrap/pull/2303) and ran the release action from main.