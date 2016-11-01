## What is SEO?

SEO is search engine optimization, or the practice of structuring your site/data
so that search engines have an easier time understanding your content. The ultimate
goal of SEO is to rank highly in relevant searches—when someone searches "ballroom dance club"
through Google in Ann Arbor, we want them to see our site as the top result!

## How does SEO work?

### HTML standards

There are several standards in HTML that, when followed, get you much of the way
to success with little effort. These include (but aren't limited to):

* A proper (and usually unique) `<title>` tag for each page
* One (and only one!) `<h1>` tag for each page
* A descriptive `<meta name="description" content="...">` tag that accurately states the content/purpose of each page
* Otherwise valid HTML

## How is SEO implemented in the site?

`jekyll` has a plugin called [`jekyll-seo-tag`](https://github.com/jekyll/jekyll-seo-tag) that does a lot of the heavy lifting for us. With a small amount of configuration, the plugin renders all the appropriate pieces on the page. Some things to configure are:

* The `title` property in the `_config.yml` file
* The `title` property in the front matter of each page
* The `description` property in the `_config.yml` file
* The `description` property in the front matter of each page
* Properties for Google Analytics and social media accounts

Usually, all you need to do is include a `title` and `description` in your new page's front matter and call it good. Read the `jekyll-seo-tag` documentation for more specifics.

## What else can I do to help with SEO?

In general, the best SEO is providing fresh, quality, interesting content for your audience. Old content is only important if it's relevant, and crappy content is just crappy content! Keep things up-to-date and interesting for the members!