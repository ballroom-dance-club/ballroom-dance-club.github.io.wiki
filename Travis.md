## What is Travis?

[Travis](https://travis-ci.org/) (sometimes Travis CI) is a [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) product. Essentially, it constantly checks to see if changes you make affect the site negatively.

## How does the site use Travis?

Our site uses Travis in a pretty simple way. Ultimately, it just collects all the files from the site
and makes sure that the HTML validates and that external links are all working. We could probably do
more fancy things like checking for accessibility and more. Travis lets us do whatever we want, for the
most part, using the `.travis.yml` file. You can read more about the available options on Travis' site.

The status and logs for builds can be found on the [Travis homepage for the project](https://travis-ci.org/ballroom-dance-club/ballroom-dance-club.github.io).