Read these instructions in order to learn about setting up your local environment for working on the website.

## Setup

These instructions are macOS-specific and will not work on Windows. Linux will have similar options but has not been tested explicitly.

### Homebrew

Install [homebrew](http://brew.sh/) so you can install a bunch of other tools a whole lot easier.

### RVM

Install [RVM](https://rvm.io/) so you can easily create a Ruby environment specifically for the website without polluting the system's Ruby. When you first go to this repository's directory from the command line, RVM should prompt you to install the appropriate version of Ruby.

### Repo

Clone [this repo](https://github.com/ballroom-dance-club/ballroom-dance-club.github.io) using `git clone`

### Install Ruby dependencies

The site runs on [Jekyll](./Jekyll), which is a Ruby gem for serving
static websites. Specifically, the site ends up on GitHub Pages,
so we have to install all the dependencies for GitHub Pages.

```shell
$ cd /path/to/cloned/ballroom-dance-club.github.io

# If you see a message from RVM complaining that a specific
# Ruby version isn't installed, follow those instructions.
# It may take a while to install Ruby.

$ gem install bundler
$ bundle install
```

### Serve the site

```shell
$ bundle exec jekyll serve
```