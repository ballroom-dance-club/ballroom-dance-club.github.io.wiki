This page will help familiarize you with Jekyll, the framework GitHub Pages
uses to serve static sites.

## Documentation

Start by reading [the Jekyll documentation](https://jekyllrb.com/docs/home/),
since they have people who spend a lot more time on their docs than we did on these.
It's pretty great documentation, though you might want to mess around with a few
things on the command line as you read so that you can fully understand what
they're getting at.

## Templates

Jekyll uses a templating language called [Liquid](http://shopify.github.io/liquid/), developed by Shopify.
Liquid lets you do things like include page fragments, use different saved layouts, and render different
pieces of HTML based on the data available in the template.

### Front matter

Jekyll has a concept called "front matter", which means content that goes first in any template.
The front matter defines things like page- or layout-specific properties. Front matter is denoted
between two sets of dashed lines, like so:

```liquid
---
prop_one: value_one
prop_two: value_two
---
```

The front matter is usually where you'll define things like your page title and description, as well
as which layout the page will use.

### Layouts

Layouts are reusable HTML skeletons that you can create so you don't have to define the same HTML
over and over again. It's especially useful if you have several different page layouts, like a landing
page with one column and the rest of the pages with a sidebar and a content column.