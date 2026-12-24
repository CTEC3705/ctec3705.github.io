---
type: exercise
title: Files and layout
weight: 1
author: Dr Graeme Stuart
---

In this exercise we give the starter its own look: a site icon, a page layout, a colour scheme that follows the user's light or dark setting, and a focus ring to match.
There is no board yet. We are getting the frame of every page right first, so that the forms, flash messages and board in the next exercises have somewhere to go.

<!--more-->

## Learning objectives

By the end of this exercise you should be able to:

- Tell which files belong in `public/` and which belong in `server/`, and explain how a file in `public/` reaches the browser
- Use the **Network** panel in the developer tools to see which files a page asks for, and whether each request succeeded
- Lay out a page with flexbox, so that the header and footer are rows and the footer stays at the bottom of the window
- Name colours and sizes once as custom properties, and use them everywhere else
- Give a page a light and a dark colour scheme with `color-scheme` and `light-dark()`, with plain fallback colours for older browsers
- Style keyboard focus with `:focus-visible`, and say how it differs from `:focus`

## Getting started {#getting-started}

1. Install [Deno][Deno install] if you haven't already.
2. Get the starter code from the [deno-starter](https://github.com/CTEC3705/deno-starter) repository. There are two ways to do this:
   - With GitHub: click **Use this template** to make your own copy of the repository, then clone your copy with `git clone`.
   - Without GitHub: click **Code**, then **Download ZIP**, and unzip the file.

   Using git gives you a history of your work, and a backup of it.
3. Open the folder in your editor and in a terminal. Run `deno task db:reset`, then `deno task dev`, and open <http://localhost:8000>.
4. Sign in as `testUser1` with the password `testUser1!`. There is also `testUser2` / `testUser2!`.

{{<figure src="images/starter-home.webp" alt="The starter home page in the browser window, signed out. The tab shows the browser's default globe icon. The Home and sign in links are stacked at the top left, and the Home heading, a sentence and the copyright line follow underneath. Everything is in the browser's default serif font." caption="The starter, before this exercise: no site icon, and no stylesheet.">}}

The project is laid out like this. There is no `public/` folder yet.

```plaintext {linenos=false}
.
├── db/
│   └── seed.json
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── schema/
│   ├── tools/
│   ├── views/
│   └── main.js
├── tasks/
├── deno.json
└── README.md
```

Commit your work after every step that works.

## Add a site icon to the browser tab {#site-icon}
<!-- Commit: f5de68d "Add a site icon to the browser tab" -->

Open the home page, then open the developer tools and look at the **Network** panel. Reload the page.

{{<figure src="images/starter-network.webp" alt="The Firefox developer tools Network panel for the starter home page. It lists two requests: a GET for /, with status 200, and a GET for favicon.ico, with status 404 in purple." caption="The Network panel shows a second request, for favicon.ico, which the server answers with 404 Not Found.">}}

The page itself loaded fine, with [`200 OK`][200], but there is a second request for `/favicon.ico` that failed with [`404 Not Found`][404].
Browsers ask every site for [`/favicon.ico`][favicon] unless the page tells them where its icon is.
A [site icon][favicon], or favicon, is the small picture in the browser tab. Ours shows the browser's default globe.

The fix has two parts: an icon file, and a [`<link>`][link element] in the page that points to it.

### Where the icon goes

The starter already has a route for files that the browser asks for directly:

**server/controllers/static.js**
```JavaScript
export function staticController(ctx) {
    const { request } = ctx;
    return serveDir(request, {
        fsRoot: "public",
        urlRoot: "assets",
    });
}
```

`serveDir` sends files from the `public/` folder when the browser asks for them under `/assets/`.
So `public/icon.svg` is served at `/assets/icon.svg`.

This is the difference between the two folders:

- `public/` holds files that the browser loads as they are: icons, stylesheets, and later scripts and images. Anything in `public/` can be downloaded by anyone who knows its address.
- `server/` holds the code that runs on the server: routes, models, views and controllers. The browser never receives these files, only the HTML that the views produce.

Download the icon, and save it as `public/icon.svg`. It is an [SVG][svg] image of four squares.

<p><a href="../../downloads/icon.svg" download="icon.svg">Download icon.svg</a></p>

**public/icon.svg**
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
    <rect x="4" y="4" width="10" height="10" />
    <rect x="18" y="4" width="10" height="10" />
    <rect x="4" y="18" width="10" height="10" />
    <rect x="18" y="18" width="10" height="10" />
</svg>
```

Save the file exactly as it is. If you type it yourself, keep the space before each `/>`: that is how `deno fmt` formats the file, and `deno fmt --check` fails without it.

```plaintext {linenos=false,hl_lines="4-5"}
.
├── db/
│   └── seed.json
├── public/
│   └── icon.svg
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── schema/
│   ├── tools/
│   ├── views/
│   └── main.js
├── tasks/
├── deno.json
└── README.md
```

### Link the icon

Now tell the browser where the icon is. Add the highlighted line to the `<head>` of the layout, so that every page links it.

**server/views/layout.js**
```Go-HTML-Template{hl_lines="6"}
            <head>
                <meta charset="utf-8">
                <title>${title}</title>
                <meta name="viewport" content="width=device-width, initial-scale=1">
                <link rel="icon" href="/assets/icon.svg">
            </head>
```

[`rel="icon"`][rel icon] tells the browser that this link is the page's icon.

Reload the page.

{{<figure src="images/icon-tab.webp" alt="The home page in the browser window. The tab now shows a small icon of four black squares next to the title Home." caption="The icon appears in the browser tab.">}}

{{<figure src="images/icon-network.webp" alt="The Firefox developer tools Network panel for the home page. It lists a GET for / and a GET for icon.svg, both with status 200. There is no request for favicon.ico." caption="The browser now asks for icon.svg, which loads with 200, and no longer asks for favicon.ico.">}}

> Browsers remember site icons, sometimes even after a normal reload. If you still see the globe, or the old `404`, reload with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> on a Mac).

## Lay out the page: header, main and footer {#layout}
<!-- Commit: ebceac9 "Lay out the page: header, main and footer" -->

Sign in, so that the header and footer show everything they can.

{{<figure src="images/icon-home-signedin.webp" alt="The signed-in home page with no stylesheet. The Home link and the sign out button are stacked at the top left. Below them are the Home heading, Signed in as 'testUser1'., and then the footer lines Signed in as 'testUser1' and © CTEC3705, also stacked on the left. All the text is in a serif font, and the footer sits just under the content." caption="Before: the page is a plain stack of elements in the browser's default look.">}}

The layout already uses the [`<header>`][header element], [`<main>`][main element] and [`<footer>`][footer element] elements, but with no stylesheet the browser lays them out in its default way: each block under the one before, as wide as the window.
The footer sits just under the content, half way up the window.

The layout's `<header>` has two children, the link to `/` and the `<nav>`.
The `<footer>` has the signed-in message and the copyright.
So we want the header and the footer to be rows, with one child at each end.

As with the icon, a stylesheet goes in `public/` and is linked from the layout.

**server/views/layout.js**
```Go-HTML-Template{hl_lines="7"}
            <head>
                <meta charset="utf-8">
                <title>${title}</title>
                <meta name="viewport" content="width=device-width, initial-scale=1">
                <link rel="icon" href="/assets/icon.svg">
                <link rel="stylesheet" href="/assets/styles.css">
            </head>
```

Create **public/styles.css**.

**public/styles.css**
```css
* {
    box-sizing: border-box;
}

:root {
    --space-s: 0.5rem;
    --space-m: 1rem;
}

body {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    margin: 0;
    font-family: system-ui, sans-serif;
    line-height: 1.5;
}

main {
    flex: 1;
}

body > header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-m);
    padding: var(--space-m);
    border-bottom: 3px solid currentColor;
}

nav {
    display: flex;
    align-items: center;
    gap: var(--space-m);
}

main,
body > footer {
    padding: var(--space-m);
}

body > footer {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: var(--space-s) var(--space-m);
    border-top: 1px solid currentColor;
}

body > footer p:last-child {
    margin-left: auto;
}

body > footer p {
    margin: 0;
}
```

Work through the stylesheet one rule at a time:

- [`box-sizing: border-box`][box-sizing] on every element makes a width or height include the padding and border, so a padded box fits inside its container instead of overflowing it.
- [`:root`][root] is the `<html>` element. Two [custom properties][custom properties], `--space-s` and `--space-m`, name the spacing that repeats, so it can be changed in one place.
- The `body` is a [flex][flexbox] column that is at least as tall as the window ([`min-height: 100vh`][min-height]). `main` has [`flex: 1`][flex], so it takes all the spare height and pushes the footer to the bottom.
- `body > header` is a flex row. `justify-content: space-between` puts the link at the left and the navigation at the right, and `align-items: center` lines them up vertically. The selector uses `>` because each page's content can have a `<header>` of its own, like the one around the `Home` heading.
- `nav` is a flex row too, with a [`gap`][gap] between its links, ready for when there is more than one.
- The footer is a row like the header. `flex-wrap: wrap` lets its lines move onto a second row on a narrow screen.
- When nobody is signed in, the footer has only the copyright. `body > footer p:last-child` gives that paragraph `margin-left: auto`, which pushes it to the right. This selector is more specific than `body > footer p`, so its margin wins even though that rule comes later.

{{<figure src="images/layout-home.webp" alt="The signed-in home page after the stylesheet. The header is a row with the Home link on the left and the sign out button on the right, above a thick dark line. The text is in a sans-serif font. The footer is at the bottom of the window, above a thin line, with Signed in as 'testUser1' on the left and © CTEC3705 on the right." caption="After: the header and footer are rows, and the footer stays at the bottom of the window.">}}

Sign out, and check that the copyright is still on the right.
In the **Network** panel, `styles.css` should load from `/assets/` with a status of `200`.

The page has its structure, but it is still black text on white.

## Add a colour scheme with custom properties and light-dark() {#colour-scheme}
<!-- Commit: af53ee4 "Add a colour scheme with custom properties and light-dark()" -->

We could write each colour directly where it is used.
That works, but the same colour would be repeated in several rules, and a dark version would need a second copy of every rule.

Instead, name every colour once on `:root`, as we did for the spacing.
Start with plain colours, which every browser understands. Add these to `:root`, above the spacing properties:

```css
    --text: #1f2328;
    --background: #f4f5f7;
    --surface: #ffffff;
    --highlight: #0b7a75;
    --border: #d0d7de;
```

Then use them. In `body`, add the text and background colours. In `body > header` and `body > footer`, add the `--surface` background, and change the border colours from `currentColor` to `--highlight` and `--border`:

**public/styles.css**
```css
body {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    margin: 0;
    font-family: system-ui, sans-serif;
    line-height: 1.5;
    color: var(--text);
    background: var(--background);
}

body > header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-m);
    padding: var(--space-m);
    background: var(--surface);
    border-bottom: 3px solid var(--highlight);
}

body > footer {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: var(--space-s) var(--space-m);
    background: var(--surface);
    border-top: 1px solid var(--border);
}
```

Links are blue and underlined by default, which doesn't match. Make them take the colour of the text around them, and colour their underline with the highlight instead. Add this to the end of the stylesheet.

```css
a {
    color: inherit;
    text-decoration-color: var(--highlight);
    text-decoration-thickness: 2px;
}
```

{{<figure src="images/colour-light.webp" alt="The signed-in home page with the colour scheme, in light mode. The page background is light grey. The header and footer are white, the line under the header is teal, and the links are dark with teal underlines." caption="The light colour scheme: a light grey page, white header and footer, and teal highlights.">}}

### Light and dark

Many people set their system to dark mode, and a bright page is hard on the eyes for them.
We want the page to follow that setting, without writing a second stylesheet.

Two additions do this. [`color-scheme: light dark`][color-scheme] tells the browser that the page supports both modes, so it also draws scrollbars and form controls to match.
[`light-dark()`][light-dark] takes two colours and picks the first in light mode and the second in dark mode.

Add `color-scheme` at the top of `:root`, and a second declaration for each colour, straight after its plain one:

**public/styles.css**
```css
:root {
    color-scheme: light dark;
    --text: #1f2328;
    --text: light-dark(#1f2328, #e6edf3);
    --background: #f4f5f7;
    --background: light-dark(#f4f5f7, #0d1117);
    --surface: #ffffff;
    --surface: light-dark(#ffffff, #161b22);
    --highlight: #0b7a75;
    --highlight: light-dark(#0b7a75, #3fb8b0);
    --border: #d0d7de;
    --border: light-dark(#d0d7de, #30363d);
    --space-s: 0.5rem;
    --space-m: 1rem;
}
```

Why write each colour twice? When two declarations set the same property, the later one wins, unless the browser doesn't understand it.
A browser that doesn't support `light-dark()` skips the second declaration and keeps the plain colour above it.
So the plain colours are a fallback, and the page still looks right in older browsers.

{{<figure src="images/colour-dark.webp" alt="The signed-in home page with the colour scheme, in dark mode. The page background is very dark, the text is light, and the header and footer are a slightly lighter dark. The line under the header and the link underlines are a lighter teal." caption="The same stylesheet in dark mode: light-dark() picks the second colour of each pair.">}}

Change your system, or the browser's, appearance setting between light and dark, and reload. The page should follow.
To try this without changing your system, the developer tools can pretend: in Chrome, open the **Rendering** panel and set **Emulate CSS prefers-color-scheme**.

## Add a themed keyboard focus ring {#focus-ring}
<!-- Commit: 82686d6 "Add a themed keyboard focus ring" -->

Sign in, click on the page, then press <kbd>Tab</kbd> to move through the links and the **sign out** button.

{{<figure src="images/focus-default.webp" alt="The signed-in home page in light mode. The Home link in the header has keyboard focus, shown by the browser's default thick black outline." caption="Before: keyboard focus is shown with the browser's default outline, which doesn't match the colour scheme.">}}

The browser draws its own outline around the focused element. It works, but it doesn't match the colours we have just chosen.

[`:focus`][focus] matches an element whenever it has focus.
[`:focus-visible`][focus-visible] matches when the browser decides that the focus should be shown, which is typically when the user is using the keyboard.
So a `:focus-visible` rule shows a ring for keyboard users, who need it to know where they are, without leaving a ring behind when someone clicks a link or button with the mouse.

Add this after the `:root` rule:

**public/styles.css**
```css
:focus-visible {
    outline: 2px solid var(--highlight);
    outline-offset: 2px;
}
```

The [`outline`][outline] is drawn in the teal `--highlight`, and [`outline-offset`][outline-offset] moves it 2px away from the element, so the ring is clearly separate from it.
Unlike a border, an outline doesn't take up space, so nothing moves when it appears.

Also add [`accent-color`][accent-color] at the end of `:root`, so that native controls such as checkboxes and radio buttons use the same teal:

```css
    accent-color: var(--highlight);
```

{{<figure src="images/focus-ring.webp" alt="The signed-in home page in light mode. The Home link in the header has keyboard focus, shown by a thin teal outline with a small gap between the outline and the link." caption="After: keyboard focus is a teal ring, separate from the link.">}}

{{<figure src="images/focus-ring-dark.webp" alt="The signed-in home page in dark mode. The Home link in the header has keyboard focus, shown by a thin light teal outline with a small gap between the outline and the link." caption="In dark mode the ring uses the lighter teal from light-dark().">}}

Press <kbd>Tab</kbd> again to move the ring to **sign out**, then click the **Home** link with the mouse. The ring should not stay on it.

## Conclusion

Every page now has a site icon, a layout, a colour scheme that follows the user's light or dark setting, and a focus ring to match.

- Files in `public/` are served at `/assets/`. Code in `server/` stays on the server.
- The `<link rel="icon">` in the layout tells the browser where the icon is, so it no longer asks for `/favicon.ico`.
- Flexbox makes the body a column with the footer at the bottom, and the header and footer rows.
- Colours and spacing are named once as custom properties. `color-scheme` and `light-dark()` add a dark mode, and the plain colours before each `light-dark()` are the fallback.
- `:focus-visible` shows a themed ring for keyboard focus.

In the next exercise, **Forms and flash**, we will style the sign-in and sign-up forms and the flash messages.

[Deno install]: https://docs.deno.com/runtime/getting_started/installation/
[favicon]: https://developer.mozilla.org/en-US/docs/Glossary/Favicon
[404]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404
[200]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/200
[link element]: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link
[rel icon]: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel#icon
[svg]: https://developer.mozilla.org/en-US/docs/Web/SVG
[header element]: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/header
[main element]: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/main
[footer element]: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/footer
[box-sizing]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/box-sizing
[root]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:root
[custom properties]: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties
[flexbox]: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox
[flex]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/flex
[gap]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/gap
[min-height]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/min-height
[color-scheme]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme
[light-dark]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/light-dark
[focus]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus
[focus-visible]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible
[outline]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/outline
[outline-offset]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/outline-offset
[accent-color]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/accent-color
