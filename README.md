# Core Web Vitals: INP demo

A one-page demo of a poor **Interaction to Next Paint (INP)**, which measures how long the page takes to respond visibly to an interaction. A good value is 200 ms or less.

## The problem

The click handler blocks the main thread for 3 seconds.

## Try it

1. Open `index.html` in a browser.
2. Click the button and notice that the page freezes before anything changes.
3. To measure it, use the Performance panel in Chrome DevTools. Throttling network and CPU makes the effect clearer.

## The fix

Let the browser paint first and move the work out of the handler (e.g. with `setTimeout`), then shorten it, split it into chunks or move it to a Web Worker.

A hint is also in the comment at the end of `index.html`.

## Other demos

[LCP](https://github.com/lchristmann/core-web-vitals-lcp-demo) · [CLS](https://github.com/lchristmann/core-web-vitals-cls-demo)

## License

[MIT](LICENSE)
