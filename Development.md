Read these instructions in order to learn about setting up your local environment for working on the website.

## Setup

These instructions are macOS-specific and will not work on Windows. Linux will have similar options but has not been tested explicitly.


### Homebrew

Install [homebrew](http://brew.sh/) so you can install a bunch of other tools a whole lot easier.


### Repo

Clone [this repo](https://github.com/ballroom-dance-club/ballroom-dance-club.github.io) using `git clone`


### RVM

Install [RVM](https://rvm.io/) so you can easily create a Ruby environment specifically for the website without polluting your system's Ruby. When you first go to this repository's directory from the command line, RVM will most likely prompt you to install the appropriate version of Ruby:

```shell
$ cd ballroom-dance-club.github.io
Required ruby-2.4.2 is not installed.
To install do: 'rvm install "ruby-2.4.2"'
```

Once you've run the installation command for the required Ruby version, change to a different directory and then back to the project directory again. This should cause RVM to create a _gemset_, or an isolated Ruby environment, for this project:

```shell
$ cd ballroom-dance-club.github.io
ruby-2.4.2 - #gemset created /Users/you/.rvm/gems/ruby-2.4.2@ballroom-dance-club
ruby-2.4.2 - #generating ballroom-dance-club wrappers - please wait
```

You can check for sure that this worked by listing the gemsets in the active Ruby version:

```shell
$ rvm gemset list

gemsets for ruby-2.4.2 (found in /Users/you/.rvm/gems/ruby-2.4.2)
   (default)
=> ballroom-dance-club
   global
```


### Install Ruby dependencies

The site runs on [Jekyll](./Jekyll), which is a Ruby gem for serving static websites.
Specifically, the site ends up on GitHub Pages,
so we have to install all the dependencies for GitHub Pages.
If you see a message from RVM complaining that a specific Ruby version isn't installed,
you should try the above steps again and debug.

```shell
$ cd ballroom-dance-club.github.io
$ gem install bundler
$ bundle install
```


### Serve the site

```shell
$ bundle exec jekyll serve
```

You should now be able to visit http://localhost:4000
to see the website running locally!

### Pushing updates to the live site

Deploying your changes to the live site is triggered
by merging those changes into the `master` branch in GitHub.
A decent workflow is to

1. Develop on a branch
1. Push the branch to GitHub
1. Open a pull request
1. Wait for [the checks](./Travis) to pass
1. Merge the branch to `master`
1. Check that things look good at https://ballroomdance.club