# NPM

### Change Global Node_Modules and Cache Folders

This can be desirable on Windows machines to avoid putting them in C:\Users\{user}\..., which in some enterprise cases, could be on a network drive (which would be exponentially slower to read from).

```sh
# These MUST be executed in the order provided!
# Set global locations
npm config -g prefix c:\dev\npm-packages
npm config -g cache c:\dev\npm-cache
# Set user-specific locations
npm config prefix c:\dev\npm-packages
npm config cache c:\dev\npm-cache
```

Check your NPM settings to validate this worked:

```sh
# Check only the values changed from default
npm config ls
# Check ALL config values
npm config ls -l
```

These locations must now be added to your PATH variable.

For Windows:

- {Windows-Key}-Break to open `System Properties`
- Click `Environment Variables`
- Under `PATH`, add `c:\dev\npm-packages;c:\dev\npm-cache`
- Click `OK` to close

To validate this worked:

- Close your command prompt window
- Open a new command prompt window
- Type `echo %PATH%`
- Verify that the new PATH locations to the NPM packages are included

### Update NPM Version

NPM can be used to update NPM.

```sh
# Check for latest version
npm view npm dist-tags
# Look for `latest`
npm install -g npm@{latest}
```

Check your Node and NPM versions

```sh
# Node version check
node -v
# NPM version check
npm -v
```

### Check for latest stable version of NPM module

`Latest` is the latest stable version.

```sh
npm view {package-name} dist-tags
```

### Install a specific version of NPM module

```sh
npm install {package-name}@{version}
```

# Bower

### Check for latest stable version of package

```sh
bower info {package-name} | grep version
```

### Install specific version of a package

```sh
bower install {package-name}#{version}
```
