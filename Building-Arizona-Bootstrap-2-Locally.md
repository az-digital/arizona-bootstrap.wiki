## Overview
The information in this document is specific to building Arizona Bootstrap 2 (Bootstrap 4). These notes do not apply to the Bootstrap 3 or 5 versions of the framework. Docker will be used to build Bootstrap locally.

## Additional docs
- [Arizona Bootstrap | Build Tools](https://digital.arizona.edu/arizona-bootstrap/docs/2.0/getting-started/build-tools/)

## Before you begin
Before you try to build Arizona Bootstrap Quickstart locally, ensure you have both Docker downloaded and installed on your machine. You also need a clone of the Arizona Bootstrap repository.

Docker needs a fair amount of memory in order to be able to properly build the docs site locally. You may need to upgrade the amount of memory it has by default, depending on your machine. These memory allocations should be sufficient in most cases:
- CPU limit: 12
- Memory limit: 16GB
- Swap: 2GB
- Virtual disk limit: 448 GB

Be sure not to over allocate memory, based on your machine's hardware.

### Useful Docker commands
After you have built your local Arizona Bootstrap documentation site, you should open a second/separate CLI window to run any `docker` or `npm` commands.

| Command | Description |
| --- | --- |
| `docker ps` | Get details about your current Docker container (i.e. obtain the container ID) |
| `docker exec -t -i <container ID> /bin/bash` | Open a bash shell for your build to run `npm` commands |
| `crtl + c` | Terminate the process/build |

### Useful `npm` commands
After opening a docker bash shell, you will be able to run `npm` commands to compile/update CSS & JS assets on your local build.

| Command | Description |
| --- | --- |
| `npm run watch` | Adds the watch command so styles will recompile every time you change and save a SCSS/JS file. |
| `npm run dist` | Compile your assets and update the local build. Useful for when making SCSS/JS changes |
| `npm run css-lint` | Run CSS lint check on your style changes. |
| `exit` | Exit your bash command prompt | 

*You can find a complete list of available npm commands in the [package.json](https://github.com/az-digital/arizona-bootstrap/blob/2.x/package.json) file.*

### CLI tips
- Use two CLI windows (you’ll need two if you’re modifying any CSS or JS).
- Expand your CLI window as wide as you can on your screen, so that when you’re looking at Docker info/output the text isn’t wrapping. If text is wrapping in the CLI window, it’s easy to mistake the Container ID for the Image ID.

## Building Bootstrap locally

### Setup local dev environment

1. Navigate to local dev folder location
    
    ```
    cd LocalDev/arizona_bootstrap
    ```
    
2. Clone `arizona-bootstrap` main branch into new folder
    
    ```
    git clone https://github.com/az-digital/arizona-bootstrap.git 2132
    ```
    
    *2132 = location of new folder*
    
3. Navigate into new folder
    
    ```
    cd 2132
    ```
    
4. Create new git branch 
    
    ```
    git checkout -b issue/2132
    ```
    
    OR checkout an existing branch
    
    ```
    git checkout issue/2132
    ```
    
5. File > Add folder to workspace
    1. Select folder that was just created in LocalDev > arizona_bootstrap


### Work on issue
1. Create a branch to work off of and switch to it.
   - Branch off of the `2.x` branch if you want to modify the Bootstrap 4.x version of AZ Bootstrap.
2. Launch Docker (or Docker Desktop).
3. Open your CLI tool, `cd` into your clone of `arizona-bootstrap`, then run:
```sh
# Builds the Docker container & Bootstrap docs site

scripts/build-container.sh
```

If everything built without issue, you should see output similar to the following:
```sh
Built in 5143 ms
Watching for changes in /arizona-bootstrap-src/{dist,package.json,site}
Watching for config changes in /arizona-bootstrap-src/config.yml
Environment: "development"
Serving pages from memory
Web Server is available at https://localhost:9001/ (bind address 0.0.0.0)
Press Ctrl + C to stop
```

4. Copy the localhost URL the output provides and paste it into a browser window. If everything worked correctly, you should see a functioning copy of the docs site.

### Debugging
If you run into troubles with your local build not working or building properly (you don’t get the output illustrated in the "Process/Steps" section), you can try the following debugging steps:
- Ensure you're synced with the latest upstream changes, or delete your local copy of AZBS and get a fresh clone
- Restart Docker
- Delete the `package-lock.json` file and run the `scripts/build-container.sh` command again.

## Committing your changes
- If you made any SCSS changes, you should run `npm run css-lint` prior to committing your changes, to save yourself time (GitHub will not build your review site if there are any lint errors).
- Ensure assets compile (CSS) before you commit your changes (if you modified any SCSS files). These are the files that should have been re-compiled upon a SCSS change:
   - .css
   - .css.map
   - .min.css
   - .min.css.map
- If your `package-lock.json` file has changes, include them in your commit.



