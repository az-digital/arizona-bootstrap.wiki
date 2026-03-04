### Overview
The overall strategy is to adjust the Arizona Barrio theme settings of a local Arizona Quickstart build to "Use local copy of AZ Bootstrap packaged with AZ Barrio". We then copy the dist files from a locally built Arizona Bootstrap PR branch into the location where Arizona Quickstart normally keeps its packaged copy of Arizona Bootstrap.

1. Build the Arizona Bootstrap PR branch locally. You can use `scripts/build-container.sh`.
2. In your Arizona Bootstrap project, locate the `dist/` directory. Take note of this, we'll come back to it later.
3. Build Arizona Quickstart locally in VS Code.
4. In the AZQS VS Code project, open the Command palette and select "Dev Containers: Attach to running container...". See [Visual Studio Code integration](https://github.com/az-digital/az_quickstart/blob/main/CONTRIBUTING.md#visual-studio-code-integration) for more.
5. Pick the one ending in "_appserver1". A new window should spawn.
6. In the new VS Code window, go to File > Open Folder... and select "app".
7. Now in the VS Code Explorer, go to `web/libraries/arizona-bootstrap/`. This is the version of Bootstrap that is packaged with AZ Barrio.
8. Now back to the local Arizona Bootstrap build. Copy your updated dist files to the _appserver VS Code window's `web/libraries/arizona-bootstrap/` folder. Put CSS files in `web/libraries/arizona-bootstrap/css/` and JS files in `web/libraries/arizona-bootstrap/js/`. For a CSS change, the required files would be:
    - arizona-bootstrap.css
    - arizona-bootstrap.css.map
    - arizona-bootstrap.min.css
    - arizona-bootstrap.min.css.map
9. Return to your original VS Code project for Arizona Quickstart and clear the caches. You can use `lando drush cr`.
10. You should now see the BS changes in your local copy of AZQS.

