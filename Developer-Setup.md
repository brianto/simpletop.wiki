# Mac OSX

## Clone respository

Run `git clone git@github.com:brianto/simpletop.git` from a terminal.

Alternatively if you prefer https, run `https://github.com/brianto/simpletop.git`. If you have a GitHub client you wish to use, refer to those installation instructions.

## Installing Node Version Manager (nvm)

[`nvm`](https://github.com/creationix/nvm) is a simple Node.js version manager.

Install `nvm` by following the install guide on their [GitHub](https://github.com/creationix/nvm) page. **Do not** install `nvm` via Homebrew because [it is unsupported](https://github.com/creationix/nvm/)

> Homebrew installation is not supported. If you have issues with homebrew-installed `nvm`, please `brew uninstall` it, and install it using the instructions below, before filing an issue.

You may need to restart your terminal for your shell to locate `nvm`.

## Installing Node.js

Run `nvm install v6.3.1`. This should match what is in this repository's `.nvmrc`.

Then run `nvm use` to switch to the correct node version.

## Clone repository

Run `git clone git@github.com:brianto/simpletop.git`.

## Installing Toolchain

Install the [`gulp`](http://gulpjs.com/) build tool by running `npm install --global gulp-cli`.

Install the [`bower`](https://bower.io/) client-side JavaScript dependency manager by running `npm install --global bower`.

Run `npm install --only=dev` to install all dependencies.

# Running

Run `gulp server` and visit [http://localhost:8000](http://localhost:8000).