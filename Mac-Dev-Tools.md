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
[Docs on Python VirtualEnv](http://docs.python-guide.org/en/latest/dev/virtualenvs/)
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

### Ruby

[Ruby on Mac Install Docs](http://railsapps.github.io/installrubyonrails-mac.html)

```
# Install GPG (encryption and validation for RVM)
brew install gpg

# Install RVM security key
command curl -sSL https://rvm.io/mpapis.asc | gpg --import -

# Install Ruby Version Manager (RVM)
\curl -L https://get.rvm.io | bash -s stable

# To use in already open shell windows (without opening a new one):
source /Users/{userName}/.rvm/scripts/rvm

# Install latest stable version of RVM
rvm get stable --autolibs=enable

# Install Ruby
rvm install ruby-2.3.1
ruby -v

# Install Ruby docs
rvm docs generate-ri

# Check gem package manager version
gem -v

# Update system gems
gem update --system
```


