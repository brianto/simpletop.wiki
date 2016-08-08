# Mac OSX

## Installing Node Version Manager (nvm)

[`nvm`](https://github.com/creationix/nvm) is a simple Node.js version manager.

Install `nvm` by following the install guide on their [GitHub](https://github.com/creationix/nvm) page. If you prefer homebrew-based installations, run `brew install nvm`.

You may need to restart your terminal for your shell to locate `nvm`.

## Installing Node.js

Run `nvm install v6.3.1`. This should match what is in this repository's `.nvmrc`.

Then run `nvm use` to switch to the correct node version.

## Clone repository

Run `git clone git@github.com:brianto/simpletop.git`.

## Installing Toolchain

Install the [`gulp`](http://gulpjs.com/) build tool by running `npm install --global gulp-cli`.

Install the [`bower`](https://bower.io/) client-side JavaScript dependency manager by running `npm install --global bower`.

Run `npm install --dev` to install all dependencies.