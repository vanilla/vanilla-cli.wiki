Some of the functions of this tool are performed in Node.js. Primarily the [build tool](). In order to use these process you need to have [`node.js`](https://nodejs.org/) and [`yarn`](https://yarnpkg.com/en/) installed. 

#### For OS X
```bash
brew install node
brew install yarn
```

#### For Debian/Ubuntu Linux
```bash
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt-get update && sudo apt-get install nodejs yarn
```