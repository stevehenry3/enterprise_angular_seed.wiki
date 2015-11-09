# Scaffolding a New Project

Install scaffolder:

```
# Globally install the Express scaffold generator
npm install -g express-generator

# View help on Express
# Can select various view engines to use here
express --help
```

Create scaffolded project using `Hogan` view engine structure (then replace with `Swig`):

```
# Scaffold using `Hogan` engine template
express -H

# Install pacakages
npm install

# Test the scaffolded app
# Uses script from packages.json -> scripts
npm start

# Open browser to localhost:3000
```

Open the root folder in your IDE.

Switch from `Hogan` to `Swig`:

```
# Add `swig` dependency
npm install --save swig

# Remove `hogan` dependency
npm uninstall --save hjs

# Open `app.js`
# Update this line from `hjs` to:
app.set('view engine', 'html');

# Set `swig` to be view engine for HTML files.
# Add these lines after "var app = express();"
var swig = require('swig');
app.engine('html', 'swig.renderFile');

# Rename view files from `.hjs` to `.html`
# ie. `error.hjs` -> `error.html`, `index.hjs` -> `index.html`

# Test application
npm start

# Open in browser to verify
localhost:3000
```
