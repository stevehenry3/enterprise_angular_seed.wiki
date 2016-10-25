# Install Brew Cask

`Brew Cask` is used for installing GUI apps.

```
# Install Cask (`tap` allows brew to open another formulae)
brew tap caskroom/cask
brew tap caskroom/versions
```

# Install Sublime Text 3

```
# Install Sublime Text 3
brew install sublime-text

# Open Sublime Text 3
subl .

# Install the package manager
# Press CTRL-` (or VIEW -> SHOW CONSOLE)
# Paste the following as a single line:
import urllib.request,os,hashlib; h = 'df21e130d211cfc94d9b0905775a7c0f' + '1e3d39e33b79698005270310898eea76'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

[Sublime Text Package Manager Instructions](https://packagecontrol.io/installation)

To add packages:
- Press `CMD-SHIFT-P`
- Type `Package Control: Install New Package`

Packages to install:
- `Babel`: ES6 support
- `jshint`: JavaScript linting (also requires `npm install -g jshint`)
- `sass`: SASS highlighting support
- `Pretty JSON`: cleans up JSON
