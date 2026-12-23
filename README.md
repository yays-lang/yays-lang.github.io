# yays-lang.github.io

The website of YAYS, for <https://yays-lang.github.io/>. YAYS is the strict subset of
YAML 1.2 that lines up with JSON, plus end-of-line comments.

The site is one page, `index.html`, with its styles in it. There is no build:
`.nojekyll` tells GitHub Pages to serve the files as they are. To see a change, open
`index.html` in a browser.

The page summarizes the [specification](https://github.com/yays-lang/yays-spec) and
[py-yays](https://github.com/yays-lang/py-yays). If it disagrees with them, they are
right and the page needs fixing. It names the spec's version, so update it when the
spec is released.

## Publishing

Changes are committed on `develop`. GitHub Pages serves `main`, which the owner
fast-forwards to publish.
