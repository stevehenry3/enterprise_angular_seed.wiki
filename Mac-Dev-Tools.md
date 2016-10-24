### XCode
- Open AppStore
- Search for `XCode`
- Click `GET`

### Homebrew
Run the following from a terminal window
```
# Install XCode tools
xcode-select --install
```

```
# Install HomeBrew
ruby -e “$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)”
```

### Python

Note that Python v2.7 usually comes with Mac. But to get other tools (ex. `pip`), will use homebrew to install.

```
# Install Python
brew install python
# Test installation
python -v

# Install VirtualEnv (support multiple versions of packages for different projects)
pip install virtualenv
```

To use `virtualenv`:
```
# Change directory to the folder
# Create new virtual env:
virtualenv {newEnvName}

# Select python interpreter version to use
virtualenv -p /usr/bin/python2.7 venv

# Active virtual env
source venv/bin/activate

# Deactivate virtual env
deactivate
```

[Docs on Python VirtualEnv](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

