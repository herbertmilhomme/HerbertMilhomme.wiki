# Contributing to this project

Looking to contribute something to this project? **Here's how you can help.**



## Requesting new web-applications

New applications mostly start as requests by the [Websites with C# community on GitHub](../../issues). Want to request a new icon? Here are some things to keep in mind:

1. Please be nice. Websites w/ C# is a happy place.
2. Please feel free to request comprehensive sets of icons related to a very specific field.
3. Please [search](../../search?type=Issues) to see if your icon request already exists. If a request is found, please add a 👍 reaction to that one.
4. Please make requests for single application, unless you are requesting a couple of strictly related features (e.g., eCommerce with Wish-List, Favorites, Comparing Prices/Features).
5. Please and thank you if you include the following:
  - Title your [new issue](../../issues/new?title=Web-App%20Request:%20) `Web-app request: feature-name` (e.g., `Icon request: magazine/comic-book reader`).
  - Include a few use cases for your requested icon. How do you plan on using it?
  - Attach a single color image or two that represent the idea you're going for.
  - Request concrete objects: it's harder to make an icon to represent happiness, it's easier to make a smiley face. ☺
6. If requesting a tutorial, guide, or wiki then include:
  - Title your [new issue](../../issues/new?title=How-to%20Request:%20[Type]%20) `How-to request: [type] problem` (e.g., `How-to request: [video tutorial] server-sided pop-up modals`).
  - Preference or preferred medium: Typed, Video, or alternative...
  - Information you're looking for, or questions you need answered.



## Suggesting assets and resource addition/removal

Asset filters are maintained by the [community on GitHub](../../pulls?q=is%3Apr+label%3Adoc).

If you feel that an asset

* violates a license
* not included in credits
* is missing (and necessary)
* contains invalid keyword(s)

please send a [PR](https://help.github.com/articles/using-pull-requests/) to the `master` branch.



## Reporting issues

Accepting all issues even those that aren't instructional requests, bug reports, or feature requests. Bugs should be isolated and reproducible problems that we can fix within the project's core. But will modify assets if necessary for compatibility concerns. Please read the following guidelines to ensure you are the paragon of bug reporting.



## Key branches

- `master` is the latest, deployed version (use for pull request if they only affect the docs)
- `gh-pages` is the hosted docs (not to be used for pull requests)
- `*-wip` branches are the official work in progress branches for the next releases. All pull requests should be submitted against the appropriate branch



## Pull requests

- Submit all pull requests against the appropriate `*-wip` branch for easier merging
- If your PR only affect the docs, feel free to push against the `master` branch
- Try not to pollute your pull request with unintended changes--keep them simple and small



## Coding standards: HTML

- Four spaces for indentation, always tab if you can
- Double quotes only, never single quotes
- Always use proper indentation
- Use tags and elements appropriate for an HTML5 doctype (e.g., self-closing tags)



## Coding standards: CSS

- Adhere to the [Recess CSS property order](http://markdotto.com/2011/11/29/css-property-order/)
- Multiple-line approach (one property and value per line)
- Always a space after a property's colon (.e.g, `display: block;` and not `display:block;`)
- End all lines with a semi-colon
- For multiple, comma-separated selectors, place each selector on its own line
- Attribute selectors, like `input[type="text"]` should always wrap the attribute's value in double quotes, for consistency and safety (see this [blog post on unquoted attribute values](http://mathiasbynens.be/notes/unquoted-attribute-values) that can lead to XSS attacks)



## Coding standards: CS-HTML (C# HTML)

- Four spaces for indentation, always tabs
- Double quotes only, never single quotes
- Always use proper indentation
- Use tags and elements appropriate for an HTML5 doctype (e.g., self-closing tags)



## Coding standards: CS (C# Class)

- Four spaces for indentation, always tab
- Double quotes only, never single quotes
- Always use proper indentation
- Camel-casing/Case-sensitive on Namespace titles (lower case first letter, capital others; `bulletProof`)



## Coding standards: SQL

- SQL should be formatted in T-SQL, and written with intentions for MS-SQL (Would still offer high compatibility for MySQL, and less code modification, for 1 to the other, than the opposite)
- Tables should be identified with `[` and `]` characters
- INT values are not quoted (`'` or `"`)
- Foreign Keys should be commented and noted (in case tables were not in order)



## License

By contributing your code, you agree to license your contribution under the terms of the ~~MIT~~ License:
- ~~http://opensource.org/licenses/mit-license.html~~



## Thanks

Thanks to FontAwesome (and Bootstrap) for their wonderful CONTRIBUTING.MD doc. It was modified to create this one.