### Overview
The overall strategy is to adjust the Arizona Barrio theme settings of a local Arizona Quickstart build to "Use local copy of AZ Bootstrap packaged with AZ Barrio". We then copy the dist files from a locally built Arizona Bootstrap PR branch into the location where Arizona Quickstart normally keeps its packaged copy of Arizona Bootstrap.

1. Build the Arizona Bootstrap PR branch locally. You can use `scripts/build-container.sh`.
2. In your Arizona Bootstrap project, locate the `dist/` directory.
3. Build Arizona Quickstart locally.
4. 