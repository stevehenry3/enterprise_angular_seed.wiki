### Install Node Version Manager (NVM)
```
# Ensure brew is updated
brew update

# Install NVM
brew install nvm
source $(brew --prefix nvm)/nvm.sh

# Add nvm command to terminal path (so it doesn't have to be manually run every time)
echo "source $(brew --prefix nvm)/nvm.sh" >> ~/.profile
```

### Install NodeJS & NPM

Find latest stable node version: [NodeJS Download Homepage](https://nodejs.org/en/)

Find latest stable NPM version that is packaged with NodeJS download: [NodeJS Download Options](https://nodejs.org/en/download/)

```
# Download latest NodeJS stable using NVM
nvm install 6.9.1
# OR (install using [n-1] cores)
# To find number of cores:
getconf _NPROCESSORS_ONLN
nvm install 6.9.1 -z 7

# Install NPM (Node Package Manager) using NVM
nvm install -g npm@3.10.8
```

NodeJS Long-Term Stable (LTS) releases follow a schedule for releasing and support/maintenance: [NodeJS LTS Schedule](https://github.com/nodejs/LTS#lts-schedule)

