# browser

A small graphical web browser written in Blood: its own HTML parser, CSS engine, and layout, drawn with `pkg/ui`.

**Status:** alpha. It reads documents; it does not run web apps, because there is no JavaScript.

## Use

```sh
blood build browser.main -o browser
./browser                                   # the start page
./browser example.com                       # an address, or words to search for
./browser page.html                         # a local file
./browser --dump example.com                # print the page as text
./browser --screenshot page.png example.com # save the window as a picture
```

`--size WxH` sets the window's size and `--scroll N` how far down it starts.

| Keys | What they do |
|---|---|
| Ctrl+L | Go to the address bar |
| Ctrl+T, Ctrl+W | Open or close a tab |
| Ctrl+R | Load the page again |
| Alt+Left, Alt+Right | Go back or ahead |

On macOS, use Cmd in place of Ctrl. Ctrl+click or middle-click opens a link in a new tab.

## Supported and missing

| Area | Supported | Missing |
|---|---|---|
| **HTML** | Error-tolerant parsing, entities, tables, lists, forms, `<details>` | The full HTML5 tree-building rules, frames, audio and video |
| **CSS** | Selectors, cascade, variables, `@media`, `@import`, block, inline, float, flex, grid, tables, positioning | Background pictures, transforms, animations, shadows, web fonts, masks, named grid lines, row sizes |
| **Pictures** | PNG, JPEG, WebP and others `pkg/image` reads; SVG files and inline drawings through `pkg/svg` | Animated pictures |
| **Forms** | Text fields, checkboxes, radio buttons, GET and POST | File uploads, multi-line editing; a `<select>` steps to its next choice on each click |
| **Network** | HTTP and HTTPS, redirects, cookies until the browser closes, compressed replies, `data:` and `file:` | Proxies, cache on disk, downloads, saved passwords |

`pkg/tls` is unaudited, so do not use this browser for anything sensitive.

## Safety

- A page from the web cannot load `file:` addresses.
- Each reply has a size limit, and each page has limits on nesting, style sheets, and pictures.
- Maps keyed by names from a page use `std.SecureMap`.

## Files

| File | What it does |
|---|---|
| `html.blood`, `dom.blood`, `entity.blood` | Text to a tree of nodes |
| `css.blood`, `value.blood`, `ua.blood` | Style sheets, values, and the browser's own sheet |
| `style.blood` | The computed style of every node |
| `layout.blood`, `boxes.blood` | Where everything goes: text and floats; flex, grid, and tables |
| `load.blood` | Fetching and decoding, on worker tasks |
| `tab.blood` | One page: loading, history, clicks, and forms |
| `main.blood` | The window and the command line |

## Tests

```sh
blood test apps/browser/
```
