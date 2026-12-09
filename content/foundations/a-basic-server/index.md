---
type: exercise
title: A basic server
weight: 1
author: Dr Graeme Stuart
---

We will start with a server-rendered web app.
This will be a reminder of how the web operates and how we structure a web server.

<!--more-->

We will start with a template containing our core framework.
So there will be no need to build a router or core tools such as data validation, flash messages and authentication/authorisation.

The task is to build a simple *todo* application where users can create *lists* of *items* and mark items as *done*.

## Learning objectives

By the end of this exercise you should be able to:

- Model lists that belong to a user, and items that belong to a list, with foreign keys and seed data
- Build pages and forms for them with plain HTML, using `POST`, `303` redirects and flash messages
- Answer `404 Not Found` for other people's lists, with a guard that checks the thing a route is about
- Validate a form with a schema, and show the problem next to the field that caused it
- Pull a repeated piece of markup into a partial when it is used a second time
- Fix layout and styling problems one at a time with small CSS changes, and say which CSS idea each change uses

## Getting started {#getting-started}

<!-- The template https://github.com/CTEC3705/deno-starter is still private, so students can't use it until it's public. -->

Create your own repository from the [Deno starter][deno starter] template.

Open [https://github.com/CTEC3705/deno-starter][deno starter], click **Use this template**, then **Create a new repository**.
Give it a name and create it. GitHub gives you a fresh history from the default branch.

Clone your new repository and open the folder.

The README in the starter tells you how to run it.

```bash {linenos=false}
deno task db:reset
deno task dev
```

Then open [http://localhost:8000][home].

Sign in as **testUser1** with the password **testUser1!**. There is also **testUser2** / **testUser2!**.
Try signing out, signing up a new account, and signing in again.

{{<figure src="images/starter-home.webp" alt="The starter home page with no styles. Blue Home and sign in links sit above a serif Home heading, the sentence Sign in or sign up to get started, and a copyright line." caption="The starter has no CSS, so every page looks like a default browser page.">}}


The starter is last year's Bookshelves app with the books, shelves and CSS taken out.
What remains is a router, helpers for rendering a page, redirecting and showing a flash message, sign-up and sign-in, and `requireUser` to guard a route.
There is a `postButton` partial for a form with one button, and folders for models, views and controllers.
The [README][deno starter] is the place to look when you need the details.

Commit your work after every step in this exercise.

## How we will add CSS {#css-steps}

CSS is easiest to learn one problem at a time.
So we won't write a stylesheet up front.
Instead, we will fix whatever problem on the page is most distracting, and then look again.
Each CSS step in this exercise has the same shape:

1. A screenshot of the page before the change, and what is wrong with it, in plain words.
2. Why it looks like that, and what CSS will fix it.
3. The change, usually ten or twenty lines.
4. A screenshot afterwards, and the next problem that we can see now.

Each CSS step also names the CSS idea that it uses, such as the box model, inheritance or specificity.
These are the ideas that make CSS predictable, and we will come back to them in the lectures.

Big layout problems come first, because they are the hardest to ignore.
Smaller things, such as colours and spacing, come later, when we are looking at the part of the page they belong to.
If you spot a problem that we don't fix, that's fine: we will come back to the app in the next exercises.

## Lay out the page {#layout}
<!-- Step: Add a stylesheet that lays out the page -->

Visit [http://localhost:8000/signin][sign in].

{{<figure src="images/step00-signin.webp" alt="The starter sign in page with no styles. The Home and sign in links are stacked at the top left, the form runs along one line, and the copyright line sits just under the form." caption="Before: the starter has no stylesheet.">}}


The page has no shape.
The footer sits wherever the content happens to end, half way up the window, and on a wide screen a long line of text would stretch from one side of the window to the other, which is hard to read.

There is no CSS yet, so the browser puts each block element under the one before, as tall as its content and as wide as the window.
This is called **flow layout**.
We want two things that flow layout won't give us: a footer at the bottom of the window, and content in a column of a readable width.

The starter already serves everything in the **public** folder from `/assets/`, so a stylesheet needs no new route.
Link it from the layout, so that every page loads it.

**server/views/layout.js**
```JavaScript{hl_lines="6"}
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
```css{hl_lines="1-16"}
/* The page is a column: header, main and footer.
   main grows to fill the space, so the footer sits at the bottom */
body {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    margin: 0;
}

/* Keep lines of text short enough to read, in the middle of the page */
main {
    flex-grow: 1;
    width: 100%;
    max-width: 50rem;
    margin-inline: auto;
}
```


- `display: flex` with `flex-direction: column` makes the body a column of its three children: the header, `main` and the footer.
- `min-height: 100vh` makes the body at least as tall as the window, and `flex-grow: 1` lets `main` take all the spare height, which pushes the footer to the bottom.
- `max-width` stops `main` growing wider than `50rem`, about 75 characters of text. `margin-inline: auto` shares the spare width equally between its left and right margins, which centres it.
- Inside a flex column, an element with automatic margins shrinks to fit its content, so `width: 100%` asks it to fill the row first.

**CSS idea:** flex layout, in a column, and automatic margins.

{{<figure src="images/step01-signin.webp" alt="The sign in page after the change. The content is in a centred column and the copyright line is at the bottom of the window. The Home and sign in links are still stacked at the top left." caption="After: the footer is at the bottom and the content is in a centred column.">}}


Open your browser's developer tools and look at the **Network** tab: `styles.css` should load with a status of `200`.
Make the window wider and narrower, and watch the column.

Now sign in. The header has three things in it, and they are stacked on top of each other.

## Put the header and footer in a row {#header-row}
<!-- Step: Put the header and footer in a row -->

{{<figure src="images/step01-home.webp" alt="The home page for testUser1. The Home link, the account link and the sign out button are stacked at the top left. The footer lines, Signed in as testUser1 and the copyright, are stacked at the bottom." caption="Before: the header and footer are stacked.">}}


The header should be a bar across the top, with the name of the site at one end and the links at the other.
Instead its parts are piled up in the corner, and so are the two lines of the footer.

The sign out button is inside a form, and a form is a block, so in flow layout it starts a new line.
The paragraphs in the footer are blocks too.
A flex container puts its children side by side in a row instead, whatever kind of element they are.
Add this to the end of **public/styles.css**.

```css
/* The header and footer are rows: one thing at each end */
body > header,
body > footer {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
}

/* The nav links and the sign out button sit side by side */
nav {
    display: flex;
    align-items: center;
    gap: 1rem;
}
```


- `body > header` means a `header` that is a child of the body. The pages have headers of their own inside `main`, and we don't want to change those.
- `justify-content: space-between` puts the spare room between the children, so the first is at one end and the last at the other. `align-items: center` lines them up across the middle of the row.
- `gap` keeps the children apart, and `flex-wrap: wrap` lets them move onto a second line when the window is narrow.
- The nav is a row too, so the account link and the sign out button sit side by side.

**CSS idea:** flex layout, in a row: the main axis and the cross axis.

{{<figure src="images/step02-home.webp" alt="The home page after the change. The Home link is at the top left and the account link and sign out button are at the top right. The two footer lines are at the bottom left and bottom right. The header and footer touch the edges of the window." caption="After: the header and footer are rows.">}}


Make the window narrow and check that the header wraps onto two lines.

Look at the edges of the window. The header and footer touch them.

## Keep away from the edges {#edges}
<!-- Step: Keep everything away from the edges of the window -->

This is the page as in the screenshot above.

The links and the footer text are right against the edges of the window.
On a phone the content of `main` would be too, because there `main` is as wide as the window.

Each element is a box, and its **padding** is the space between its content and its edge.
We can give every child of the body some padding.

There is a catch.
`main` has `width: 100%`, and by default padding is added on top of the width, so `main` would become wider than the window and the page would scroll sideways on a phone.
`box-sizing: border-box` changes the rule, so the width includes the padding and the border.
Most stylesheets set it for every element, and so will we.
Add this to the end of **public/styles.css**.

```css
/* Padding and borders count inside an element's width, not on top of it */
* {
    box-sizing: border-box;
}

/* Keep everything away from the edges of the window */
body > * {
    padding: 0.5rem 1rem;
}
```


- `*` matches every element, so all our boxes are measured the same way, including the form controls that we will add later.
- `body > *` matches every child of the body: the header, `main`, the footer and, later, a message under the header.
- `padding: 0.5rem 1rem` is half a line of padding at the top and bottom, and a whole line at the sides.

**CSS idea:** the box model: content, padding, border and margin, and `box-sizing`.

{{<figure src="images/step03-home.webp" alt="The home page after the change. The header, the content and the footer all have a little space between them and the edges of the window." caption="After: everything has room.">}}


Open the developer tools, pick `main` with the element picker and look at the box model diagram in the **Computed** or **Layout** panel.
Turn on the device toolbar, choose a phone, and check that the page doesn't scroll sideways.

Now that the layout is settled, the text stands out. It is in an old-fashioned serif font.

## Use a clear font {#font}
<!-- Step: Use a clear font everywhere -->

{{<figure src="images/step03-signin.webp" alt="The sign in page. All the text is in a serif font, and the text in the fields and the button is smaller than the rest." caption="Before: the browser's default fonts.">}}


The browser's default font is a serif font, which is harder to read on a screen, and the lines are close together.
The inputs and the button use a different, smaller font again.

Many CSS properties, including the font properties, are **inherited**: when we set them on an element, its children get the same value unless something says otherwise.
So we only need to set the font once, on the body.
Form controls are the exception: the browser gives them a font of their own, so we ask them to inherit it.
Add this to the end of **public/styles.css**.

```css
/* A clear font for the whole page; children inherit it from the body */
body {
    font-family: system-ui, sans-serif;
    line-height: 1.5;
}

/* Form controls don't inherit the font unless we ask */
input,
button {
    font: inherit;
}
```


- `system-ui` is the font that the computer uses for its own menus and windows, and `sans-serif` is the fallback.
- `line-height: 1.5` puts more space between the lines, which makes paragraphs easier to read.
- `font: inherit` sets every font property of inputs and buttons to the value of their parent.

**CSS idea:** inheritance.

{{<figure src="images/step04-signin.webp" alt="The sign in page after the change. All the text, including the fields and the button, is in a clear sans-serif font. The form still runs along one line." caption="After: one clear font.">}}


Pick one of the paragraphs with the element picker. In the **Computed** panel, `font-family` says that it is inherited from `body`.

The sign in form is hard to read now that we can see it properly. Its fields wrap wherever they happen to fit.

## Stack the sign in fields {#stack}
<!-- Step: Put each sign in and sign up field on its own line -->

This is the sign in page as in the screenshot above.

The labels, fields and button of a form should be in a column, so that you can read down it.
Instead they run along a line, and on a narrow screen they would wrap in odd places.

Labels, inputs and buttons are **inline** elements, so in flow layout they sit side by side like words in a sentence.
A **grid** with one column puts each child of the form in a row of its own, with a gap between the rows.

We will want forms like this again, so we will make a class we can reuse, called `stack`.
Give the sign in form the class.

**server/views/signin.js**
```JavaScript
            <form method="POST" class="stack">
```


Do the same for the sign up form.

**server/views/signup.js**
```JavaScript
            <form method="POST" class="stack">
```


Add this to the end of **public/styles.css**.

```css
/* A reusable column: each child on its own line, evenly spaced */
.stack {
    display: grid;
    gap: 0.5rem;
    max-width: 24rem;
}

.stack button {
    justify-self: start;
}
```


- `display: grid` with no columns set makes one column, with one row for each child.
- `gap` puts space between the rows, and `max-width` stops the fields becoming too wide on a wide screen.
- In a grid, children stretch across the column. `justify-self: start` stops the button stretching, so it keeps its natural width.

**CSS idea:** grid layout, and a reusable class.

{{<figure src="images/step05-signin.webp" alt="The sign in page after the change. The labels, fields and button are in a single column, one under the other." caption="After: the form is a column.">}}


Check that the sign up page looks the same.
Pick the form and look for the **grid** badge next to it in the **Elements** panel. Click it to see the grid's lines on the page.

Now sign in. A message appears under the header, but it is easy to miss.

## Give the page a main colour {#colour}
<!-- Step: Give the page a main colour -->

{{<figure src="images/step05-home.webp" alt="The home page for testUser1. It is black text on white with default blue links. The header has no background, and nothing on the page has a colour of its own." caption="Before: the page has no colour of its own.">}}


The page works and the layout is settled, but it is uninspiring.
It is black on white with the browser's default blue and purple links, and nothing tells you where the header ends or what this app is.

The browser has no design of its own, only defaults.
Colour is a decision that we have to make, and a small set of colours is easier to live with than many.
We will start with one main colour, a deep blue, and use it in two places: for the links and for a bar behind the header.

A colour that is used in more than one place should have a name, so that we can change it in one place and nothing gets out of step.
A **custom property** is a name for a value.
Its name starts with `--`, we set it on `:root`, which is the `html` element, and every element can read it with `var()`.
Add this to the end of **public/styles.css**.

```css
/* Our main colour, named so that we can use it in more than one place */
:root {
    --brand: #1e3a8a;
}

/* Links are in the brand colour */
a {
    color: var(--brand);
}

/* The header is a bar in the brand colour, with white text */
body > header {
    background: var(--brand);
    color: white;
}

/* A link on the bar must not be the bar's own colour: take the white text instead */
body > header a {
    color: inherit;
}
```


- `--brand` is our blue. `#1e3a8a` has a contrast ratio of 10.4 to 1 against white, so it is easy to read as link text, and white text on it has the same ratio. The accessibility guidelines ask for at least 4.5 to 1.
- `a` matches every link and makes it the brand colour.
- `body > header` is the bar. It gets the brand colour as a background and white text.
- A link in the bar would now be blue on blue, because `body > header a` is more **specific** than `a`: it names two elements and a child relationship, and the more specific rule wins. `color: inherit` makes those links take the header's white text instead.

**CSS ideas:** custom properties, and specificity.

{{<figure src="images/step06-home.webp" alt="The home page after the change. The header is a dark blue bar with white links and a white sign out button. The links in the page are dark blue." caption="After: a blue header bar and blue links.">}}


Pick a link in the bar with the element picker. In the **Styles** panel, the rule for `a` is crossed out, because the more specific rule for `body > header a` won.

The page now has an identity.
The flash message that appears after you sign in is still easy to miss.

## Make the flash message stand out {#flash}
<!-- Step: Make the flash message stand out -->

{{<figure src="images/step06-flash.webp" alt="The home page just after signing in, with the navy header bar. A line saying Signed in as testUser1 sits under the header and looks like any other paragraph." caption="Before: the flash message looks like ordinary text.">}}


The starter shows a flash message after you sign in, sign up or sign out.
It is meant to tell you that something happened, but it looks like any other paragraph, so most people won't notice it.

The message is a paragraph with `id="flash"`.
Every box can have a background and a border, and a pale background with a thick bar down one side is a common way to make a message stand out.
We will use a pale yellow and an amber, which sit well with the blue.
Add this to the end of **public/styles.css**.

```css
/* Make the flash message stand out */
#flash {
    background: #fffbeb;
    border-left: 0.5rem solid #fbbf24;
}
```


`#flash` matches the element whose `id` is `flash`.
The message is a child of the body, so it already has padding from the **Keep away from the edges** step.
Its text is black on a pale yellow, which has a contrast ratio of 20 to 1. The amber bar only decorates the message, and the words carry the meaning.

**CSS idea:** the box model: background and border.

The amber is a second colour that we expect to use again.
We will give it a name when it is used a second time.

{{<figure src="images/step07-flash.webp" alt="The home page just after signing in. The Signed in as testUser1 message is in a pale yellow band with an amber bar down its left edge, under the blue header." caption="After: the flash message stands out.">}}


Reload the page. The message goes, because a flash message is only shown once.

That is enough CSS for the starter pages. Now we can build the app.

## A page for lists {#lists-page}
<!-- Step: Send guests to sign in and give signed-in users a lists page -->

The home page of this app is going to be your lists.
A guest has no lists, so a guest who asks for the home page should be sent to sign in.
We will build the page in the smallest way that works, and then fill it in.

The home controller now redirects guests, and otherwise hands over to a new `listsController`.

**server/controllers/home.js**
```JavaScript{hl_lines="1-2 4 6-7"}
import { redirect } from "../tools/redirect.js";
import { listsController } from "./lists.js";

// Guests have nothing to see yet, so send them to sign in
export function homeController(ctx) {
    if (!ctx.user) return redirect("/signin", ctx);
    return listsController(ctx);
}
```


Create the lists controller and view.
For now the view is just a heading.

**server/controllers/lists.js**
```JavaScript{hl_lines="1-7"}
import { render } from "../tools/render.js";
import { listsView } from "../views/lists.js";

export function listsController(ctx) {
    ctx.data.title = "Your lists";
    return render(listsView, ctx);
}
```


**server/views/lists.js**
```JavaScript{hl_lines="1-12"}
import { html } from "../tools/html.js";

export function listsView() {
    return html`
        <section>
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
        </section>
    `;
}
```


**server/views/home.js** is no longer used, so delete it.
In the layout, rename the site from "Home" to "Lists", and add a lists link to the nav for signed-in users.

**server/views/layout.js**
```JavaScript{hl_lines="6 20 49"}
import { html } from "../tools/html.js";
import { postButton } from "./partials/postButton.js";

export function layout(content, ctx) {
    const { data, url, user } = ctx;
    const title = data.title ? `${data.title} | Lists` : "Lists";

    return html`
        <!DOCTYPE html>
        <html lang="en">
            <head>
                <meta charset="utf-8">
                <title>${title}</title>
                <meta name="viewport" content="width=device-width, initial-scale=1">
                <link rel="icon" href="/assets/icon.svg">
                <link rel="stylesheet" href="/assets/styles.css">
            </head>
            <body>
                <header>
                    <a href="/">Lists</a>
                    <nav>
                        ${authLinks(user, url.pathname)}
                    </nav>
                </header>
                ${flashMessage(data.flash)}
                <main>
                ${content}
                </main>
                <footer>
                    ${userMessage(user)}
                    <p>&copy; CTEC3705</p>
                </footer>
            </body>
        </html>
    `;
}

function flashMessage(flash) {
    return flash ? html`<p id="flash" role="status" tabindex="0">${flash}</p>` : "";
}

function userMessage(user) {
    return user ? html`<p>Signed in as '${user.username}'</p>` : "";
}

function authLinks(user, path) {
    if (!user) return navLink("/signin", "sign in", path);
    return html`
        ${navLink("/", "lists", path)}
        ${navLink("/account", "account", path)}
        ${postButton("/signout", "sign out")}
    `;
}

// A header link, marked as the current page when it matches the path exactly
function navLink(href, content, path) {
    return html`<a href="${href}" aria-current="${
        href === path ? "page" : "false"
    }">${content}</a>`;
}
```


Check that visiting [http://localhost:8000/][lists] when you are signed out takes you to the sign in page, and that when you are signed in you see the **Your lists** heading.

{{<figure src="images/step08-home.webp" alt="The lists page for testUser1. It has a Your lists heading and a short sentence. The header has a small underlined Lists link on the left and lists, account and sign out on the right." caption="The lists page is a heading for now.">}}


Look at the header. There are two links called **Lists** and **lists**, and they look the same.

## Make the site name stand out {#brand}
<!-- Step: Make the site name look like a name, not a link -->

This is the lists page as in the screenshot above, with its small underlined **Lists** link at the left of the header.

The name of the site at the left of the header should look like a name.
Now that the nav has a **lists** link too, it looks like just another link, and the white-on-blue bar needs something to catch the eye.

A second colour will do that.
We will use an amber, `#fbbf24`, which has a contrast ratio of 6.2 to 1 on our blue, so it is readable as text on the bar.
It is also the amber of the flash message, so this is its second use, and it gets a name of its own.
Add `--accent` to the rule for `:root`, and use it in the flash message.

**public/styles.css**
```css{hl_lines="3"}
:root {
    --brand: #1e3a8a;
    --accent: #fbbf24;
}
```


**public/styles.css**
```css{hl_lines="3-4"}
#flash {
    background: #fffbeb;
    border-left: 0.5rem solid var(--accent);
}
```


We need a way to pick out the link, so give it a class, `brand`.

**server/views/layout.js**
```JavaScript{hl_lines="3"}
            <body>
                <header>
                    <a href="/" class="brand">Lists</a>
                    <nav>
                        ${authLinks(user, url.pathname)}
                    </nav>
                </header>
```


Add this to the end of **public/styles.css**.

**public/styles.css**
```css{hl_lines="1-5"}
.brand {
    font-size: 1.25rem;
    font-weight: bold;
    text-decoration: none;
    color: var(--accent);
}
```


- `.brand` matches any element with the class `brand`. It makes the text bigger and bold, and `text-decoration: none` takes away the underline.
- The text is amber. A rule for `body > header a` already makes links in the bar white, so why does this rule win? A class selector is more **specific** than any number of element names, so `.brand` beats it.

**CSS ideas:** specificity again, and reusing a custom property.

{{<figure src="images/step09-home.webp" alt="The lists page after the change. Lists at the left of the header is bigger and bold, with no underline." caption="After: the site name looks like a name.">}}


Pick the brand link in the developer tools. In the **Styles** panel, the rule for `body > header a` is crossed out, because `.brand` is more specific.

## Lists in the database {#lists-table}
<!-- Step: Create the lists table and seed some lists -->

A list belongs to a user, and has a title.
Add a `lists` table to **tasks/db-create.js**.

**tasks/db-create.js**
```JavaScript{hl_lines="3 23-31"}
import { db } from "../server/models/db.js";

db.exec("DROP TABLE IF EXISTS lists");
db.exec("DROP TABLE IF EXISTS sessions");
db.exec("DROP TABLE IF EXISTS users");

db.exec(`
    CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE NOT NULL,
        hashedPassword TEXT NOT NULL
    )
`);

db.exec(`
    CREATE TABLE sessions (
        id TEXT PRIMARY KEY,
        userId INTEGER NOT NULL,
        expires TEXT NOT NULL,
        FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
    )
`);

db.exec(`
    CREATE TABLE lists (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        ownerId INTEGER NOT NULL,
        title TEXT NOT NULL,
        FOREIGN KEY (ownerId) REFERENCES users(id) ON DELETE CASCADE
    )
`);
```


- `ownerId` holds the `id` of the user who owns the list. It is a foreign key, so the database won't store a list for a user that doesn't exist.
- `ON DELETE CASCADE` means that deleting a user deletes their lists too.

> We drop the `lists` table before the others, because it refers to `users`.
> SQLite checks foreign keys for us in this project, so we don't need to switch that on.

Create the model with one function for now, `createList`. The seed task needs it.

**server/models/lists.js**
```JavaScript{hl_lines="1-9"}
import { db } from "./db.js";

export function createList(ownerId, title) {
    return db.prepare(`
        INSERT INTO lists(ownerId, title)
        VALUES (:ownerId, :title)
        RETURNING *
    `).get({ ownerId, title });
}
```


Give each user some lists in **db/seed.json**, and make the seed task create them.

**db/seed.json**
```json{hl_lines="5-9 13-16"}
{
    "users": [
        {
            "username": "testUser1",
            "password": "testUser1!",
            "lists": [
                { "title": "Shopping" },
                { "title": "Coursework" }
            ]
        },
        {
            "username": "testUser2",
            "password": "testUser2!",
            "lists": [
                { "title": "Weekend" }
            ]
        }
    ]
}
```


**tasks/db-seed.js**
```JavaScript{hl_lines="3 6-9"}
import seed from "../db/seed.json" with { type: "json" };
import { createUser } from "../server/models/users.js";
import { createList } from "../server/models/lists.js";

for (const user of seed.users) {
    const { id: userId } = await createUser(user);
    for (const list of user.lists) {
        createList(userId, list.title);
    }
}
```


The seed task passes the whole user, `lists` and all, to `createUser`, which only uses the `username` and `password`.

Nothing in the browser changes yet. Rebuild the database.

```bash {linenos=false}
deno task db:reset
```

Check that the command finishes without an error.
We will see the lists in the next step.

## Showing lists {#show-lists}
<!-- Step: Show the signed-in user's lists as links -->

The lists page needs to find the signed-in user's lists.
Add `getListsByOwnerId` to the model.

**server/models/lists.js**
```JavaScript{hl_lines="3-8"}
import { db } from "./db.js";

export function getListsByOwnerId(ownerId) {
    return db.prepare(
        `SELECT * FROM lists WHERE ownerId=:ownerId ORDER BY id`,
    ).all({ ownerId });
}

export function createList(ownerId, title) {
    return db.prepare(`
        INSERT INTO lists(ownerId, title)
        VALUES (:ownerId, :title)
        RETURNING *
    `).get({ ownerId, title });
}
```


The controller passes the lists to the view.

**server/controllers/lists.js**
```JavaScript{hl_lines="1 7"}
import { getListsByOwnerId } from "../models/lists.js";
import { render } from "../tools/render.js";
import { listsView } from "../views/lists.js";

export function listsController(ctx) {
    ctx.data.title = "Your lists";
    ctx.data.lists = getListsByOwnerId(ctx.user.id);
    return render(listsView, ctx);
}
```


The view shows each list as a link to a page for that list, or says there are none.
We use the `html` helper twice, once for each list and once for the message, so nothing a user typed is put into the page without escaping.

**server/views/lists.js**
```JavaScript{hl_lines="3-4 11-16"}
import { html } from "../tools/html.js";

export function listsView(ctx) {
    const { data: { lists } } = ctx;
    return html`
        <section>
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul>
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p>You have no lists yet.</p>`}
        </section>
    `;
}
```


Visit [http://localhost:8000/][lists] as **testUser1**.

{{<figure src="images/step11-home.webp" alt="The lists page with two links under the heading, Shopping and Coursework, in a small bullet list." caption="The lists are a plain bullet list of links.">}}


The links go to pages that don't exist yet.
Click one.

{{<figure src="images/step11-notfound.webp" alt="A page with a Not found heading and the sentence The requested resource was not found." caption="A list has no page yet, so the link leads to Not found.">}}


Check that **testUser1** sees **Shopping** and **Coursework**, and that **testUser2** sees only **Weekend**.

The lists work, but they are hard to see: two small links, close together.

## Show the lists as cards {#cards}
<!-- Step: Show the lists as cards -->

This is the lists page as in the screenshot above.

These lists are the most important thing on the page, and the things we want people to click.
A bullet list of small links, packed together and pushed in from the left, doesn't say that.

The bullets and the indent come from the browser's own stylesheet: a `ul` gets `list-style-type: disc` and some padding on the left.
We can switch those off, and draw a box round each item, so that each list is a card.
Items in a list will need the same look later, so this is a class we can reuse, `cards`.

**server/views/lists.js**
```JavaScript{hl_lines="1"}
            <ul class="cards">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
```


Add this to the end of **public/styles.css**.

```css
/* A reusable list of cards: no bullets, each item in a box */
.cards {
    list-style: none;
    padding: 0;
    display: grid;
    gap: 0.5rem;
}

.cards > li {
    border: 1px solid #ccc;
    border-radius: 0.5rem;
    padding: 0.5rem 1rem;
}
```


- `list-style: none` removes the bullets and `padding: 0` removes the indent.
- The `ul` is a grid, so its items are in a column with a gap between them.
- `.cards > li` matches each `li` that is a child of a `.cards` list. Each one gets a thin border, rounded corners and padding inside.

**CSS idea:** the browser's default styles, and a reusable class.

{{<figure src="images/step12-home.webp" alt="The lists page after the change. Shopping and Coursework are each in a rounded box that spans the column, with a small gap between them." caption="After: each list is a card.">}}


## A page for one list {#list-page}
<!-- Step: Open a list on its own page -->

Now we can build the page that the links lead to.
First we need to find one list by its `id`.

**server/models/lists.js**
```JavaScript{hl_lines="9-12"}
import { db } from "./db.js";

export function getListsByOwnerId(ownerId) {
    return db.prepare(
        `SELECT * FROM lists WHERE ownerId=:ownerId ORDER BY id`,
    ).all({ ownerId });
}

export function getListById(id) {
    return db.prepare(`SELECT * FROM lists WHERE id=:id`).get({ id });
}

export function createList(ownerId, title) {
    return db.prepare(`
        INSERT INTO lists(ownerId, title)
        VALUES (:ownerId, :title)
        RETURNING *
    `).get({ ownerId, title });
}
```


The route will be `/lists/:listId`. Every route that works on a list has to find it first, and answer `404` if it isn't there, so that job belongs in a middleware, `withList`.

**server/middleware/resources.js**
```JavaScript{hl_lines="1-12"}
import { getListById } from "../models/lists.js";
import { NotFoundError } from "../tools/errors.js";

export function withList(ctx, next) {
    const { params: { listId } } = ctx;
    const list = getListById(Number(listId));
    if (!list) {
        throw new NotFoundError(`List ${listId} not found`);
    }
    ctx.data.list = list;
    return next(ctx);
}
```


`NotFoundError` is already in the starter, and the error middleware turns it into a **Not found** page.
`withList` puts the list on `ctx.data.list` for the controller and the view to use.

**server/controllers/lists.js**
```JavaScript{hl_lines="3 11-16"}
import { getListsByOwnerId } from "../models/lists.js";
import { render } from "../tools/render.js";
import { listView } from "../views/list.js";
import { listsView } from "../views/lists.js";

export function listsController(ctx) {
    ctx.data.title = "Your lists";
    ctx.data.lists = getListsByOwnerId(ctx.user.id);
    return render(listsView, ctx);
}

export function listController(ctx) {
    const { data: { list } } = ctx;
    ctx.data.title = list.title;
    return render(listView, ctx);
}
```


The view shows the title, with a link back to all the lists.

**server/views/list.js**
```JavaScript{hl_lines="1-13"}
import { html } from "../tools/html.js";

export function listView(ctx) {
    const { data: { list } } = ctx;
    return html`
        <section>
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
        </section>
    `;
}
```


Register the route. Only signed-in users may use it.

**server/main.js**
```JavaScript{hl_lines="3 21 43"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import { listController } from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requireUser } from "./middleware/access.js";
import { withList } from "./middleware/resources.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.get("/lists/:listId", mustBeSignedIn, withList, listController);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


Visit [http://localhost:8000/lists/1][list 1] as **testUser1**.

{{<figure src="images/step13-list.webp" alt="The page for the Shopping list. A small all lists link is above the heading Shopping." caption="A list's page has its title and a link back.">}}


Check that the links on the lists page work, that [http://localhost:8000/lists/99][list 99] gives **Not found**, and that a signed-out user is sent to sign in.

Now sign out, sign in as **testUser2** and visit [http://localhost:8000/lists/1][list 1].
You can read **testUser1**'s shopping list.

## Only the owner {#owner}
<!-- Step: Only the owner of a list may open it -->

Anyone who is signed in can read any list if they know its address.
The starter already has `requirePermission`, a middleware that takes a function and the name of a resource, and answers `404` when the function says no.
We only need to say what the permission is.

**server/tools/permissions.js**
```JavaScript{hl_lines="1-2"}
// Only the owner of a list may see it or change it, or anything in it
export const canUseList = (user, list) => user?.id === list.ownerId;
```


Use it on the route, after `withList` has found the list.

**server/main.js**
```JavaScript{hl_lines="20 22 30-32 47"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import { listController } from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requirePermission, requireUser } from "./middleware/access.js";
import { withList } from "./middleware/resources.js";
import { canUseList } from "./tools/permissions.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

// Someone else's list is a 404, so nobody can tell it exists
const mayUseList = requirePermission(canUseList, "list");

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.get("/lists/:listId", mustBeSignedIn, withList, mayUseList, listController);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


We answer `404 Not Found`, rather than `403 Forbidden`, so that nobody can find out which lists exist.

Visit [http://localhost:8000/lists/1][list 1] as **testUser2**.

{{<figure src="images/step14-other.webp" alt="The Not found page, as seen by testUser2 asking for a list that belongs to testUser1." caption="Other people's lists are Not found.">}}


Check that **testUser2** gets **Not found** for list 1, can open list 3, and that **testUser1** can still open lists 1 and 2.

## Creating a list {#create-list}
<!-- Step: Let users create lists -->

Add a form to the lists page where a user can name a new list.
It posts to `/lists`, and has a label, a field and a button.

**server/views/lists.js**
```JavaScript{hl_lines="16-21"}
import { html } from "../tools/html.js";

export function listsView(ctx) {
    const { data: { lists } } = ctx;
    return html`
        <section>
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul class="cards">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p>You have no lists yet. Create one below.</p>`}
            <form id="new-list" method="POST" action="/lists">
                <label for="new-list-title">New list</label>
                <input id="new-list-title" name="title" autocomplete="off">
                <button>create list</button>
            </form>
        </section>
    `;
}
```


The controller reads the title from the form, creates the list for the signed-in user, sets a flash message and redirects to the new list.
We can use `user.id` without checking, because the route is behind `mustBeSignedIn`.

**server/controllers/lists.js**
```JavaScript{hl_lines="1-2 13-20"}
import { createList, getListsByOwnerId } from "../models/lists.js";
import { redirect } from "../tools/redirect.js";
import { render } from "../tools/render.js";
import { listView } from "../views/list.js";
import { listsView } from "../views/lists.js";

export function listsController(ctx) {
    ctx.data.title = "Your lists";
    ctx.data.lists = getListsByOwnerId(ctx.user.id);
    return render(listsView, ctx);
}

export async function createListController(ctx) {
    const { request, user } = ctx;
    const form = await request.formData();
    const list = createList(user.id, form.get("title"));
    ctx.flash = `List '${list.title}' created`;
    return redirect(`/lists/${list.id}`, ctx);
}

export function listController(ctx) {
    const { data: { list } } = ctx;
    ctx.data.title = list.title;
    return render(listView, ctx);
}
```


Register the route.

**server/main.js**
```JavaScript{hl_lines="3 47"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import { createListController, listController } from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requirePermission, requireUser } from "./middleware/access.js";
import { withList } from "./middleware/resources.js";
import { canUseList } from "./tools/permissions.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

// Someone else's list is a 404, so nobody can tell it exists
const mayUseList = requirePermission(canUseList, "list");

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.post("/lists", mustBeSignedIn, createListController);
app.get("/lists/:listId", mustBeSignedIn, withList, mayUseList, listController);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


Create a list called **Holiday**.

{{<figure src="images/step15-created.webp" alt="The page for the new Holiday list. The flash message under the header says List 'Holiday' created." caption="A new list is created, and the flash message says so.">}}


Check that the new list appears on the lists page.

Now press **create list** with the field left empty, and go back to the lists page.

{{<figure src="images/step15-blank.webp" alt="The lists page with a thin empty card under the Coursework card." caption="A list with no title is an empty card that can't be clicked.">}}


Nothing checks the title, but first, look at the form.
Run `deno task db:reset` to get rid of the unnamed list.

## Give the field room {#row}
<!-- Step: Let the new list field take the width of the form -->

{{<figure src="images/step15-home.webp" alt="The lists page. Under the cards, the New list label, a short field and the create list button sit close together on one line, with empty space after them." caption="Before: the field is short.">}}


The form works, and it is already on one line, because its label, field and button are inline elements.
But the field is short, so a long title won't fit, and the form doesn't line up with the cards above it.

We want the field to take all the room that the label and the button leave.
In a flex row, `flex-grow` does that: it shares out the spare space in the row to the children that ask for it.
A row like this, with one part that grows, is useful in lots of places, so make a reusable class, `row`.

**server/views/lists.js**
```JavaScript{hl_lines="1"}
            <form id="new-list" class="row" method="POST" action="/lists">
                <label for="new-list-title">New list</label>
                <input id="new-list-title" name="title" autocomplete="off">
                <button>create list</button>
            </form>
```


Add this to the end of **public/styles.css**.

```css
/* A reusable row: children side by side, an input takes the spare room */
.row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.5rem;
}

.row > input {
    flex-grow: 1;
}
```


- `.row` is a flex row whose children are lined up across the middle, with a gap between them. `flex-wrap: wrap` moves the button onto its own line when the window is too narrow.
- `.row > input` matches an input that is a child of a `.row`. It grows to fill the space.

**CSS idea:** flexible sizing with `flex-grow`.

{{<figure src="images/step16-home.webp" alt="The lists page after the change. The New list field stretches from its label to the create list button, which lines up with the right edge of the cards." caption="After: the field fills the row.">}}


Make the window narrow and watch the field shrink, and then the button move onto the next line.

## Checking the title {#validate-title}
<!-- Step: Check the title of a new list -->

We check the sign up form with a schema, and we can do the same here.
A list needs a title that is not empty and not too long.

**server/schema/title.js**
```JavaScript{hl_lines="1-9"}
import { maxLength, required } from "../tools/validators.js";

// Lists and items both need a short title
export const titleSchema = {
    title: {
        displayName: "Title",
        validators: [required, maxLength(100)],
    },
};
```


Add the validation to the route with `withValidation`.
When the title is bad it shows `listsController` again, with a `400` status, the message and the text the user typed, so the controller for the lists page has to be able to cope with that.

**server/main.js**
```JavaScript{hl_lines="3 11 27 49"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import { createListController, listController, listsController } from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import { titleSchema } from "./schema/title.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requirePermission, requireUser } from "./middleware/access.js";
import { withList } from "./middleware/resources.js";
import { canUseList } from "./tools/permissions.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);
const validateNewList = withValidation(titleSchema, listsController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

// Someone else's list is a 404, so nobody can tell it exists
const mayUseList = requirePermission(canUseList, "list");

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.post("/lists", mustBeSignedIn, validateNewList, createListController);
app.get("/lists/:listId", mustBeSignedIn, withList, mayUseList, listController);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


The controller no longer needs to read the form, because `withValidation` has done it and put the checked title on `ctx.validated`.

**server/controllers/lists.js**
```JavaScript{hl_lines="13-15"}
import { createList, getListsByOwnerId } from "../models/lists.js";
import { redirect } from "../tools/redirect.js";
import { render } from "../tools/render.js";
import { listView } from "../views/list.js";
import { listsView } from "../views/lists.js";

export function listsController(ctx) {
    ctx.data.title = "Your lists";
    ctx.data.lists = getListsByOwnerId(ctx.user.id);
    return render(listsView, ctx);
}

export function createListController(ctx) {
    const { user, validated: { title } } = ctx;
    const list = createList(user.id, title);
    ctx.flash = `List '${list.title}' created`;
    return redirect(`/lists/${list.id}`, ctx);
}

export function listController(ctx) {
    const { data: { list } } = ctx;
    ctx.data.title = list.title;
    return render(listView, ctx);
}
```


The form needs to show the problem and keep what was typed.

**server/views/lists.js**
```JavaScript{hl_lines="4 19-21 23"}
import { html } from "../tools/html.js";

export function listsView(ctx) {
    const { data: { lists, errors, values } } = ctx;
    return html`
        <section>
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul class="cards">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p>You have no lists yet. Create one below.</p>`}
            <form id="new-list" class="row" method="POST" action="/lists">
                <label for="new-list-title">New list</label>
                <input id="new-list-title" name="title" autocomplete="off"
                    value="${values?.title ?? ""}"
                    aria-describedby="new-list-error" aria-invalid="${Boolean(errors?.title)}">
                <button>create list</button>
                <span id="new-list-error">${errors?.title ?? ""}</span>
            </form>
        </section>
    `;
}
```


- `value` puts the text the user typed back into the field.
- `aria-invalid` marks the field as invalid.
- `aria-describedby` points to the message, so a screen reader reads the message with the field.
- The message goes in a `span` at the end of the form.

Press **create list** with the field empty.

{{<figure src="images/step17-error.webp" alt="The lists page after pressing create list with an empty field. The message Title is a required field is squeezed onto the end of the form row, after the button, in ordinary black text." caption="An empty title is refused, with a message.">}}


Check that an empty title shows the message and gives a `400` status in the **Network** tab, that a title of 101 characters is refused and a title of 100 is not, and that **Holiday** can still be created.

The message is there, but it is hard to spot.

## Make the error clear {#errors}
<!-- Step: Make the error message clear -->

This is the page as in the screenshot above.

An error message should be easy to see, and it should be clear which field it is about.
This one is in ordinary text, squeezed onto the end of the row, and the field looks just like it did before.

The message is a child of the `.row`, so the flex row puts it beside the button.
`flex-basis` sets the size a flex child starts from, and a child that starts at the full width of the row has to wrap onto a line of its own.
The field already says that it is invalid, with `aria-invalid="true"`, and CSS can select an element by an attribute like that.

We want the same red for the message and for the field's border.
Errors need a colour that is clearly different from our blue and amber, and a dark red, `#9b1c1c`, is 8.2 to 1 against white.
It is used twice, so it is a custom property, and it joins `--brand` and `--accent` in the rule for `:root`.

**public/styles.css**
```css{hl_lines="4"}
:root {
    --brand: #1e3a8a;
    --accent: #fbbf24;
    --danger: #9b1c1c;
}
```


Give the message a class, `field-error`.

**server/views/lists.js**
```JavaScript{hl_lines="7"}
            <form id="new-list" class="row" method="POST" action="/lists">
                <label for="new-list-title">New list</label>
                <input id="new-list-title" name="title" autocomplete="off"
                    value="${values?.title ?? ""}"
                    aria-describedby="new-list-error" aria-invalid="${Boolean(errors?.title)}">
                <button>create list</button>
                <span id="new-list-error" class="field-error">${errors?.title ?? ""}</span>
            </form>
```


Add this to the end of **public/styles.css**.

**public/styles.css**
```css
.field-error {
    color: var(--danger);
}

.row > .field-error {
    flex-basis: 100%;
}

[aria-invalid="true"] {
```


**public/styles.css**
```css
[aria-invalid="true"] {
    border: 2px solid var(--danger);
}
```


- `.field-error` makes the message red, and `.row > .field-error` starts it at the full width of the row.
- `[aria-invalid="true"]` matches any element with that attribute and value, and gives it a red border.

**CSS ideas:** custom properties, extending a set of colours, and attribute selectors.

{{<figure src="images/step18-error.webp" alt="The lists page after the change. The field has a red border, and the red message Title is a required field is on its own line under the field." caption="After: the error is clear.">}}


Change the value of `--danger` in the developer tools and watch the message and the border change together.

<!-- Seam: if this exercise is split in two, Lists ends here and Items starts with the next section. -->

## Items in the database {#items-table}
<!-- Step: Create the items table and seed some items -->

An item belongs to a list and has a title.
This is the same shape as the lists, so we will go through it more quickly.

**tasks/db-create.js**
```JavaScript{hl_lines="3 33-41"}
import { db } from "../server/models/db.js";

db.exec("DROP TABLE IF EXISTS items");
db.exec("DROP TABLE IF EXISTS lists");
db.exec("DROP TABLE IF EXISTS sessions");
db.exec("DROP TABLE IF EXISTS users");

db.exec(`
    CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE NOT NULL,
        hashedPassword TEXT NOT NULL
    )
`);

db.exec(`
    CREATE TABLE sessions (
        id TEXT PRIMARY KEY,
        userId INTEGER NOT NULL,
        expires TEXT NOT NULL,
        FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
    )
`);

db.exec(`
    CREATE TABLE lists (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        ownerId INTEGER NOT NULL,
        title TEXT NOT NULL,
        FOREIGN KEY (ownerId) REFERENCES users(id) ON DELETE CASCADE
    )
`);

db.exec(`
    CREATE TABLE items (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        listId INTEGER NOT NULL,
        title TEXT NOT NULL,
        FOREIGN KEY (listId) REFERENCES lists(id) ON DELETE CASCADE
    )
`);
```


**server/models/items.js**
```JavaScript{hl_lines="1-9"}
import { db } from "./db.js";

export function createItem(listId, title) {
    return db.prepare(`
        INSERT INTO items(listId, title)
        VALUES (:listId, :title)
        RETURNING *
    `).get({ listId, title });
}
```


Nest some items under each list in the seed data.

**db/seed.json**
```json{hl_lines="7-8 15"}
{
    "users": [
        {
            "username": "testUser1",
            "password": "testUser1!",
            "lists": [
                { "title": "Shopping", "items": ["Milk", "Bread", "Apples"] },
                { "title": "Coursework", "items": ["Read the brief", "Plan the video"] }
            ]
        },
        {
            "username": "testUser2",
            "password": "testUser2!",
            "lists": [
                { "title": "Weekend", "items": ["Wash the car", "Call home"] }
            ]
        }
    ]
}
```


**tasks/db-seed.js**
```JavaScript{hl_lines="4 9-12"}
import seed from "../db/seed.json" with { type: "json" };
import { createUser } from "../server/models/users.js";
import { createList } from "../server/models/lists.js";
import { createItem } from "../server/models/items.js";

for (const user of seed.users) {
    const { id: userId } = await createUser(user);
    for (const list of user.lists) {
        const { id: listId } = createList(userId, list.title);
        for (const title of list.items) {
            createItem(listId, title);
        }
    }
}
```


Rebuild the database.

```bash {linenos=false}
deno task db:reset
```

Check that the command finishes without an error.

## Showing items {#show-items}
<!-- Step: Show the items in a list -->

Add `getItemsByListId` to the items model.

**server/models/items.js**
```JavaScript{hl_lines="3-8"}
import { db } from "./db.js";

export function getItemsByListId(listId) {
    return db.prepare(
        `SELECT * FROM items WHERE listId=:listId ORDER BY id`,
    ).all({ listId });
}

export function createItem(listId, title) {
    return db.prepare(`
        INSERT INTO items(listId, title)
        VALUES (:listId, :title)
        RETURNING *
    `).get({ listId, title });
}
```


The list controller passes the items to its view.

**server/controllers/lists.js**
```JavaScript{hl_lines="1 24"}
import { getItemsByListId } from "../models/items.js";
import { createList, getListsByOwnerId } from "../models/lists.js";
import { redirect } from "../tools/redirect.js";
import { render } from "../tools/render.js";
import { listView } from "../views/list.js";
import { listsView } from "../views/lists.js";

export function listsController(ctx) {
    ctx.data.title = "Your lists";
    ctx.data.lists = getListsByOwnerId(ctx.user.id);
    return render(listsView, ctx);
}

export function createListController(ctx) {
    const { user, validated: { title } } = ctx;
    const list = createList(user.id, title);
    ctx.flash = `List '${list.title}' created`;
    return redirect(`/lists/${list.id}`, ctx);
}

export function listController(ctx) {
    const { data: { list } } = ctx;
    ctx.data.title = list.title;
    ctx.data.items = getItemsByListId(list.id);
    return render(listView, ctx);
}
```


The view shows them in a list, or says that the list is empty.
A list of items should look like the list of lists, and we already have a class for that, so give the `ul` the `cards` class.

**server/views/list.js**
```JavaScript{hl_lines="4 11-16"}
import { html } from "../tools/html.js";

export function listView(ctx) {
    const { data: { list, items } } = ctx;
    return html`
        <section>
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            <ul class="cards">
                ${items.map((item) => html`
                    <li>${item.title}</li>
                `)}
            </ul>
            ${items.length ? "" : html`<p>Nothing in this list yet.</p>`}
        </section>
    `;
}
```


Visit [http://localhost:8000/lists/1][list 1].

{{<figure src="images/step20-list.webp" alt="The Shopping page with Milk, Bread and Apples, each in a rounded card." caption="The items of a list, already looking like cards.">}}


This is why we made `cards` a class: the items look right with no new CSS.

Check that each list shows its own items.
Lists made with the form have no items, and say so.

## Adding items {#add-items}
<!-- Step: Let users add items to a list -->

Now a user needs to add items.
The form we need is a label, a field and a button, which posts a title.
It is the form that we made for the lists, with different words.
We have a reason to share it now that it will be used twice.

Create a partial, **server/views/partials/titleForm.js**, with the parts that change as parameters.

**server/views/partials/titleForm.js**
```JavaScript{hl_lines="1-15"}
import { html } from "../../tools/html.js";

// A one-field form for a new list or a new item, with room for the server's error message
export function titleForm({ id, action, label, button, errors, values }) {
    return html`
        <form id="${id}" class="row" method="POST" action="${action}">
            <label for="${id}-title">${label}</label>
            <input id="${id}-title" name="title" autocomplete="off"
                value="${values?.title ?? ""}"
                aria-describedby="${id}-error" aria-invalid="${Boolean(errors?.title)}">
            <button>${button}</button>
            <span id="${id}-error" class="field-error">${errors?.title ?? ""}</span>
        </form>
    `;
}
```


The partial keeps the `row` and `field-error` classes, so every form made with it gets the same CSS.

Use it in the lists page, where the form was, and the lists page should look and work exactly as before.

**server/views/lists.js**
```JavaScript{hl_lines="2 18-25"}
import { html } from "../tools/html.js";
import { titleForm } from "./partials/titleForm.js";

export function listsView(ctx) {
    const { data: { lists, errors, values } } = ctx;
    return html`
        <section>
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul class="cards">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p>You have no lists yet. Create one below.</p>`}
            ${titleForm({
                id: "new-list",
                action: "/lists",
                label: "New list",
                button: "create list",
                errors,
                values,
            })}
        </section>
    `;
}
```


Use it in the list page too, above the items.

**server/views/list.js**
```JavaScript{hl_lines="2 5 12-19 25"}
import { html } from "../tools/html.js";
import { titleForm } from "./partials/titleForm.js";

export function listView(ctx) {
    const { data: { list, items, errors, values } } = ctx;
    return html`
        <section>
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            ${titleForm({
                id: "new-item",
                action: `/lists/${list.id}/items`,
                label: "New item",
                button: "add",
                errors,
                values,
            })}
            <ul class="cards">
                ${items.map((item) => html`
                    <li>${item.title}</li>
                `)}
            </ul>
            ${items.length ? "" : html`<p>Nothing in this list yet. Add an item above.</p>`}
        </section>
    `;
}
```


The controller for the new route is like the one for a new list.

**server/controllers/items.js**
```JavaScript{hl_lines="1-9"}
import { createItem } from "../models/items.js";
import { redirect } from "../tools/redirect.js";

export function createItemController(ctx) {
    const { data: { list }, validated: { title } } = ctx;
    const item = createItem(list.id, title);
    ctx.flash = `Added '${item.title}'`;
    return redirect(`/lists/${list.id}`, ctx);
}
```


Register the route.
It checks that the list is the user's, and checks the title with the same schema as the lists do.
A bad title shows the list page again.

**server/main.js**
```JavaScript{hl_lines="3 29 53-60"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import { createItemController } from "./controllers/items.js";
import { createListController, listController, listsController } from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import { titleSchema } from "./schema/title.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requirePermission, requireUser } from "./middleware/access.js";
import { withList } from "./middleware/resources.js";
import { canUseList } from "./tools/permissions.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);
const validateNewList = withValidation(titleSchema, listsController);
const validateNewItem = withValidation(titleSchema, listController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

// Someone else's list is a 404, so nobody can tell it exists
const mayUseList = requirePermission(canUseList, "list");

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.post("/lists", mustBeSignedIn, validateNewList, createListController);
app.get("/lists/:listId", mustBeSignedIn, withList, mayUseList, listController);
app.post(
    "/lists/:listId/items",
    mustBeSignedIn,
    withList,
    mayUseList,
    validateNewItem,
    createItemController,
);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


{{<figure src="images/step21-added.webp" alt="The Shopping page after adding Eggs. The flash message says Added 'Eggs', and a new item form is above the cards." caption="A new item is added, and the flash message says so.">}}


Check that you can add an item, that an empty title shows the message, and that an item called `<b>bold</b>` is shown as typed.
Check that the lists page still works and that creating a list still shows the same errors.

## Which items are done {#done-state}
<!-- Step: Show which items are done -->

An item is either done or not done.
Add a `done` column to the table, which starts as not done.

**tasks/db-create.js**
```JavaScript{hl_lines="39"}
import { db } from "../server/models/db.js";

db.exec("DROP TABLE IF EXISTS items");
db.exec("DROP TABLE IF EXISTS lists");
db.exec("DROP TABLE IF EXISTS sessions");
db.exec("DROP TABLE IF EXISTS users");

db.exec(`
    CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE NOT NULL,
        hashedPassword TEXT NOT NULL
    )
`);

db.exec(`
    CREATE TABLE sessions (
        id TEXT PRIMARY KEY,
        userId INTEGER NOT NULL,
        expires TEXT NOT NULL,
        FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
    )
`);

db.exec(`
    CREATE TABLE lists (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        ownerId INTEGER NOT NULL,
        title TEXT NOT NULL,
        FOREIGN KEY (ownerId) REFERENCES users(id) ON DELETE CASCADE
    )
`);

db.exec(`
    CREATE TABLE items (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        listId INTEGER NOT NULL,
        title TEXT NOT NULL,
        done INTEGER NOT NULL DEFAULT 0,
        FOREIGN KEY (listId) REFERENCES lists(id) ON DELETE CASCADE
    )
`);
```


SQLite has no boolean, so it stores `true` and `false` as `1` and `0`.
The model turns them back into booleans, and has a function to set `done`, which the seed task needs.

**server/models/items.js**
```JavaScript{hl_lines="3-7 11 21-29"}
import { db } from "./db.js";

// SQLite stores true and false as 1 and 0, so turn them back into booleans
function toItem(row) {
    return { ...row, done: Boolean(row.done) };
}

export function getItemsByListId(listId) {
    return db.prepare(
        `SELECT * FROM items WHERE listId=:listId ORDER BY id`,
    ).all({ listId }).map(toItem);
}

export function createItem(listId, title) {
    return db.prepare(`
        INSERT INTO items(listId, title)
        VALUES (:listId, :title)
        RETURNING *
    `).get({ listId, title });
}

export function updateItemDoneById(id, done) {
    return toItem(
        db.prepare(`UPDATE items SET done=:done WHERE id=:id RETURNING *`).get({
            id,
            done: Number(done),
        }),
    );
}
```


Say which items are done in the seed data, and make the seed task set them.

**db/seed.json**
```json{hl_lines="7-8 15"}
{
    "users": [
        {
            "username": "testUser1",
            "password": "testUser1!",
            "lists": [
                { "title": "Shopping", "items": ["Milk", "Bread", "Apples"], "done": ["Bread"] },
                { "title": "Coursework", "items": ["Read the brief", "Plan the video"], "done": [] }
            ]
        },
        {
            "username": "testUser2",
            "password": "testUser2!",
            "lists": [
                { "title": "Weekend", "items": ["Wash the car", "Call home"], "done": ["Call home"] }
            ]
        }
    ]
}
```


**tasks/db-seed.js**
```JavaScript{hl_lines="4 11-14"}
import seed from "../db/seed.json" with { type: "json" };
import { createUser } from "../server/models/users.js";
import { createList } from "../server/models/lists.js";
import { createItem, updateItemDoneById } from "../server/models/items.js";

for (const user of seed.users) {
    const { id: userId } = await createUser(user);
    for (const list of user.lists) {
        const { id: listId } = createList(userId, list.title);
        for (const title of list.items) {
            const { id: itemId } = createItem(listId, title);
            if (list.done.includes(title)) {
                updateItemDoneById(itemId, true);
            }
        }
    }
}
```


Show a checkbox for each item, ticked when the item is done.
It is disabled, because we have no way to save a change yet.

**server/views/list.js**
```JavaScript{hl_lines="22-27"}
import { html } from "../tools/html.js";
import { titleForm } from "./partials/titleForm.js";

export function listView(ctx) {
    const { data: { list, items, errors, values } } = ctx;
    return html`
        <section>
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            ${titleForm({
                id: "new-item",
                action: `/lists/${list.id}/items`,
                label: "New item",
                button: "add",
                errors,
                values,
            })}
            <ul class="cards">
                ${items.map((item) => html`
                    <li>
                        <label>
                            <input type="checkbox" ${item.done ? "checked" : ""} disabled>
                            ${item.title}
                        </label>
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p>Nothing in this list yet. Add an item above.</p>`}
        </section>
    `;
}
```


Rebuild the database.

```bash {linenos=false}
deno task db:reset
```

{{<figure src="images/step22-list.webp" alt="The Shopping page with Milk, Bread and Apples, each with a small checkbox in its card. Only Bread's checkbox is ticked, and all three are greyed out." caption="The checkboxes show which items are done.">}}


Check that **Bread** is ticked in **Shopping**, that **Call home** is ticked in **Weekend**, and that you can't change a checkbox.

## Marking an item as done {#save-done}
<!-- Step: Let users mark items as done, with a checkbox and a save button -->

Each item becomes a small form with a checkbox and a save button: tick the box, press save, and the form posts.
The route is `/lists/:listId/items/:itemId/done`.

Every route that works on an item has to find the item, so that job is a middleware, like `withList`.
It must only find an item through its own list, so that nobody can change an item by putting it in the address of a list they own.

**server/middleware/resources.js**
```JavaScript{hl_lines="1 14-24"}
import { getItemById } from "../models/items.js";
import { getListById } from "../models/lists.js";
import { NotFoundError } from "../tools/errors.js";

export function withList(ctx, next) {
    const { params: { listId } } = ctx;
    const list = getListById(Number(listId));
    if (!list) {
        throw new NotFoundError(`List ${listId} not found`);
    }
    ctx.data.list = list;
    return next(ctx);
}

// Use after withList: an item is only found through the list it belongs to
export function withItem(ctx, next) {
    const { params: { itemId }, data: { list } } = ctx;
    const item = getItemById(Number(itemId));
    if (!item || item.listId !== list.id) {
        throw new NotFoundError(`Item ${itemId} not found in list ${list.id}`);
    }
    ctx.data.item = item;
    return next(ctx);
}
```


The middleware needs a way to find one item.
The model gets `getItemById`.
When there is no such item `toItem` has to leave it alone, so that `withItem` can see that it isn't there.

**server/models/items.js**
```JavaScript{hl_lines="5 15-18"}
import { db } from "./db.js";

// SQLite stores true and false as 1 and 0, so turn them back into booleans
function toItem(row) {
    if (!row) return row;
    return { ...row, done: Boolean(row.done) };
}

export function getItemsByListId(listId) {
    return db.prepare(
        `SELECT * FROM items WHERE listId=:listId ORDER BY id`,
    ).all({ listId }).map(toItem);
}

export function getItemById(id) {
    return toItem(db.prepare(`SELECT * FROM items WHERE id=:id`).get({ id }));
}

export function createItem(listId, title) {
    return db.prepare(`
        INSERT INTO items(listId, title)
        VALUES (:listId, :title)
        RETURNING *
    `).get({ listId, title });
}

export function updateItemDoneById(id, done) {
    return toItem(
        db.prepare(`UPDATE items SET done=:done WHERE id=:id RETURNING *`).get({
            id,
            done: Number(done),
        }),
    );
}
```


A checkbox is only part of a form's data when it is ticked, so the controller sets `done` to whether the form has a `done` field.

**server/controllers/items.js**
```JavaScript{hl_lines="1 10-18"}
import { createItem, updateItemDoneById } from "../models/items.js";
import { redirect } from "../tools/redirect.js";

export function createItemController(ctx) {
    const { data: { list }, validated: { title } } = ctx;
    const item = createItem(list.id, title);
    ctx.flash = `Added '${item.title}'`;
    return redirect(`/lists/${list.id}`, ctx);
}

// The checkbox is only in the form's data when it is ticked
export async function updateItemDoneController(ctx) {
    const { request, data: { list, item } } = ctx;
    const form = await request.formData();
    const { title, done } = updateItemDoneById(item.id, form.has("done"));
    ctx.flash = done ? `'${title}' is done` : `'${title}' is not done yet`;
    return redirect(`/lists/${list.id}`, ctx);
}
```


Change the view to put each item's checkbox in a form with a save button.

**server/views/list.js**
```JavaScript{hl_lines="23-29"}
import { html } from "../tools/html.js";
import { titleForm } from "./partials/titleForm.js";

export function listView(ctx) {
    const { data: { list, items, errors, values } } = ctx;
    return html`
        <section>
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            ${titleForm({
                id: "new-item",
                action: `/lists/${list.id}/items`,
                label: "New item",
                button: "add",
                errors,
                values,
            })}
            <ul class="cards">
                ${items.map((item) => html`
                    <li>
                        <form method="POST" action="/lists/${list.id}/items/${item.id}/done">
                            <label>
                                <input type="checkbox" name="done" ${item.done ? "checked" : ""}>
                                ${item.title}
                            </label>
                            <button>save</button>
                        </form>
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p>Nothing in this list yet. Add an item above.</p>`}
        </section>
    `;
}
```


Register the route.

**server/main.js**
```JavaScript{hl_lines="3 23 61-68"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import { createItemController, updateItemDoneController } from "./controllers/items.js";
import { createListController, listController, listsController } from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import { titleSchema } from "./schema/title.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requirePermission, requireUser } from "./middleware/access.js";
import { withItem, withList } from "./middleware/resources.js";
import { canUseList } from "./tools/permissions.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);
const validateNewList = withValidation(titleSchema, listsController);
const validateNewItem = withValidation(titleSchema, listController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

// Someone else's list is a 404, so nobody can tell it exists
const mayUseList = requirePermission(canUseList, "list");

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.post("/lists", mustBeSignedIn, validateNewList, createListController);
app.get("/lists/:listId", mustBeSignedIn, withList, mayUseList, listController);
app.post(
    "/lists/:listId/items",
    mustBeSignedIn,
    withList,
    mayUseList,
    validateNewItem,
    createItemController,
);
app.post(
    "/lists/:listId/items/:itemId/done",
    mustBeSignedIn,
    withList,
    mayUseList,
    withItem,
    updateItemDoneController,
);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


{{<figure src="images/step23-list.webp" alt="The Shopping page. Each item card has a checkbox, its title and a save button after it, on one line." caption="Every item has a save button.">}}


Check that you can tick **Milk**, press **save** and see that it is done, and that you can untick it again.
Tick a checkbox and leave the page without saving. What happens when you come back?
Check that **testUser2** gets **Not found** for [http://localhost:8000/lists/1][list 1].

## Deleting items {#delete-items}
<!-- Step: Let users delete items -->

An item needs a delete button.
It is a form with a single button, which is what the sign out button is, and the starter has a partial for it.

**server/views/partials/postButton.js**
```JavaScript
import { html } from "../../tools/html.js";

export function postButton(action, label) {
    return html`
        <form method="POST" action="${action}">
            <button>${label}</button>
        </form>
    `;
}
```


The model deletes an item by its `id`.

**server/models/items.js**
```JavaScript{hl_lines="27-30"}
import { db } from "./db.js";

// SQLite stores true and false as 1 and 0, so turn them back into booleans
function toItem(row) {
    if (!row) return row;
    return { ...row, done: Boolean(row.done) };
}

export function getItemsByListId(listId) {
    return db.prepare(
        `SELECT * FROM items WHERE listId=:listId ORDER BY id`,
    ).all({ listId }).map(toItem);
}

export function getItemById(id) {
    return toItem(db.prepare(`SELECT * FROM items WHERE id=:id`).get({ id }));
}

export function createItem(listId, title) {
    return db.prepare(`
        INSERT INTO items(listId, title)
        VALUES (:listId, :title)
        RETURNING *
    `).get({ listId, title });
}

export function deleteItemById(id) {
    return db.prepare(`DELETE FROM items WHERE id=:id RETURNING *`).get({ id });
}

export function updateItemDoneById(id, done) {
    return toItem(
        db.prepare(`UPDATE items SET done=:done WHERE id=:id RETURNING *`).get({
            id,
            done: Number(done),
        }),
    );
}
```


The controller deletes it, sets a flash message and redirects to the list.

**server/controllers/items.js**
```JavaScript{hl_lines="1 19-25"}
import { createItem, deleteItemById, updateItemDoneById } from "../models/items.js";
import { redirect } from "../tools/redirect.js";

export function createItemController(ctx) {
    const { data: { list }, validated: { title } } = ctx;
    const item = createItem(list.id, title);
    ctx.flash = `Added '${item.title}'`;
    return redirect(`/lists/${list.id}`, ctx);
}

// The checkbox is only in the form's data when it is ticked
export async function updateItemDoneController(ctx) {
    const { request, data: { list, item } } = ctx;
    const form = await request.formData();
    const { title, done } = updateItemDoneById(item.id, form.has("done"));
    ctx.flash = done ? `'${title}' is done` : `'${title}' is not done yet`;
    return redirect(`/lists/${list.id}`, ctx);
}

export function deleteItemController(ctx) {
    const { data: { list, item } } = ctx;
    deleteItemById(item.id);
    ctx.flash = `Deleted '${item.title}'`;
    return redirect(`/lists/${list.id}`, ctx);
}
```


Use `postButton` after the form in the view.

**server/views/list.js**
```JavaScript{hl_lines="2 31"}
import { html } from "../tools/html.js";
import { postButton } from "./partials/postButton.js";
import { titleForm } from "./partials/titleForm.js";

export function listView(ctx) {
    const { data: { list, items, errors, values } } = ctx;
    return html`
        <section>
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            ${titleForm({
                id: "new-item",
                action: `/lists/${list.id}/items`,
                label: "New item",
                button: "add",
                errors,
                values,
            })}
            <ul class="cards">
                ${items.map((item) => html`
                    <li>
                        <form method="POST" action="/lists/${list.id}/items/${item.id}/done">
                            <label>
                                <input type="checkbox" name="done" ${item.done ? "checked" : ""}>
                                ${item.title}
                            </label>
                            <button>save</button>
                        </form>
                        ${postButton(`/lists/${list.id}/items/${item.id}/delete`, "delete")}
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p>Nothing in this list yet. Add an item above.</p>`}
        </section>
    `;
}
```


Register the route, with the same checks as the one that marks an item as done.

**server/main.js**
```JavaScript{hl_lines="3-7 73-80"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import {
    createItemController,
    deleteItemController,
    updateItemDoneController,
} from "./controllers/items.js";
import { createListController, listController, listsController } from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import { titleSchema } from "./schema/title.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requirePermission, requireUser } from "./middleware/access.js";
import { withItem, withList } from "./middleware/resources.js";
import { canUseList } from "./tools/permissions.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);
const validateNewList = withValidation(titleSchema, listsController);
const validateNewItem = withValidation(titleSchema, listController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

// Someone else's list is a 404, so nobody can tell it exists
const mayUseList = requirePermission(canUseList, "list");

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.post("/lists", mustBeSignedIn, validateNewList, createListController);
app.get("/lists/:listId", mustBeSignedIn, withList, mayUseList, listController);
app.post(
    "/lists/:listId/items",
    mustBeSignedIn,
    withList,
    mayUseList,
    validateNewItem,
    createItemController,
);
app.post(
    "/lists/:listId/items/:itemId/done",
    mustBeSignedIn,
    withList,
    mayUseList,
    withItem,
    updateItemDoneController,
);
app.post(
    "/lists/:listId/items/:itemId/delete",
    mustBeSignedIn,
    withList,
    mayUseList,
    withItem,
    deleteItemController,
);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


{{<figure src="images/step24-list.webp" alt="The Shopping page. In each item card, the delete button is on a line of its own under the checkbox, the title and the save button." caption="Each item has a delete button.">}}


Check that you can delete an item, and that the flash message names it.
Check that the other buttons still work.

The delete buttons work, but every card is now twice as tall as it needs to be.

## One line for each item {#item-row}
<!-- Step: Put each item's controls on one line -->

This is the page as in the screenshot above.

Each item should be one line: the checkbox and the title, the save button, and the delete button at the far end where it is hard to press by mistake.
Instead the delete button sits under the rest, which makes the list long and hard to scan.

Each item holds two forms, and a form is a block, so the second starts a new line.
We already have a class that puts things in a row: `row`.
Give it to each item.

**server/views/list.js**
```JavaScript{hl_lines="3"}
            <ul class="cards">
                ${items.map((item) => html`
                    <li class="row">
                        <form method="POST" action="/lists/${list.id}/items/${item.id}/done">
                            <label>
                                <input type="checkbox" name="done" ${item.done ? "checked" : ""}>
                                ${item.title}
                            </label>
                            <button>save</button>
                        </form>
                        ${postButton(`/lists/${list.id}/items/${item.id}/delete`, "delete")}
                    </li>
                `)}
            </ul>
```


That puts the two forms side by side.
To push the delete button to the end, the first form should take the spare room.
Add this to the end of **public/styles.css**.

```css
/* In a row, a form that comes first takes the spare room */
.row > form:first-child {
    flex-grow: 1;
}
```


`.row > form:first-child` matches a form that is the first child of a `.row`.
It grows, like the input in the new list form.

**CSS idea:** combining selectors: the child combinator and `:first-child`.

{{<figure src="images/step25-list.webp" alt="The Shopping page after the change. Each card is one line, with the checkbox, title and save button on the left and the delete button at the right." caption="After: each item is one line.">}}


## Deleting a list {#delete-list}
<!-- Step: Let users delete a list -->

The last job is to delete a whole list.
The model deletes it by its `id`.

**server/models/lists.js**
```JavaScript{hl_lines="20-23"}
import { db } from "./db.js";

export function getListsByOwnerId(ownerId) {
    return db.prepare(
        `SELECT * FROM lists WHERE ownerId=:ownerId ORDER BY id`,
    ).all({ ownerId });
}

export function getListById(id) {
    return db.prepare(`SELECT * FROM lists WHERE id=:id`).get({ id });
}

export function createList(ownerId, title) {
    return db.prepare(`
        INSERT INTO lists(ownerId, title)
        VALUES (:ownerId, :title)
        RETURNING *
    `).get({ ownerId, title });
}

export function deleteListById(id) {
    return db.prepare(`DELETE FROM lists WHERE id=:id RETURNING *`).get({ id });
}
```


The controller deletes it, sets a flash message and redirects to the lists page.
We don't need to delete the items first, because the database deletes them for us when the list goes.

**server/controllers/lists.js**
```JavaScript{hl_lines="2 27-34"}
import { getItemsByListId } from "../models/items.js";
import { createList, deleteListById, getListsByOwnerId } from "../models/lists.js";
import { redirect } from "../tools/redirect.js";
import { render } from "../tools/render.js";
import { listView } from "../views/list.js";
import { listsView } from "../views/lists.js";

export function listsController(ctx) {
    ctx.data.title = "Your lists";
    ctx.data.lists = getListsByOwnerId(ctx.user.id);
    return render(listsView, ctx);
}

export function createListController(ctx) {
    const { user, validated: { title } } = ctx;
    const list = createList(user.id, title);
    ctx.flash = `List '${list.title}' created`;
    return redirect(`/lists/${list.id}`, ctx);
}

export function listController(ctx) {
    const { data: { list } } = ctx;
    ctx.data.title = list.title;
    ctx.data.items = getItemsByListId(list.id);
    return render(listView, ctx);
}

// The database deletes the list's items too (ON DELETE CASCADE)
export function deleteListController(ctx) {
    const { data: { list } } = ctx;
    deleteListById(list.id);
    ctx.flash = `Deleted '${list.title}'`;
    return redirect("/", ctx);
}
```


Put a button at the bottom of the list page, with `postButton` again.

**server/views/list.js**
```JavaScript{hl_lines="36"}
import { html } from "../tools/html.js";
import { postButton } from "./partials/postButton.js";
import { titleForm } from "./partials/titleForm.js";

export function listView(ctx) {
    const { data: { list, items, errors, values } } = ctx;
    return html`
        <section>
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            ${titleForm({
                id: "new-item",
                action: `/lists/${list.id}/items`,
                label: "New item",
                button: "add",
                errors,
                values,
            })}
            <ul class="cards">
                ${items.map((item) => html`
                    <li class="row">
                        <form method="POST" action="/lists/${list.id}/items/${item.id}/done">
                            <label>
                                <input type="checkbox" name="done" ${item.done ? "checked" : ""}>
                                ${item.title}
                            </label>
                            <button>save</button>
                        </form>
                        ${postButton(`/lists/${list.id}/items/${item.id}/delete`, "delete")}
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p>Nothing in this list yet. Add an item above.</p>`}
            ${postButton(`/lists/${list.id}/delete`, "delete this list")}
        </section>
    `;
}
```


Register the route. It only needs `withList` and `mayUseList`, because we are working on the list.

**server/main.js**
```JavaScript{hl_lines="8-13 62-68"}
import { accountController } from "./controllers/account.js";
import { homeController } from "./controllers/home.js";
import {
    createItemController,
    deleteItemController,
    updateItemDoneController,
} from "./controllers/items.js";
import {
    createListController,
    deleteListController,
    listController,
    listsController,
} from "./controllers/lists.js";
import { staticController } from "./controllers/static.js";
import { Router } from "./tools/router.js";
import { withLogs } from "./middleware/logging.js";
import { withErrors } from "./middleware/errors.js";
import { withValidation } from "./middleware/validation.js";
import { createUserController, signupFormController } from "./controllers/users.js";
import { userSchema } from "./schema/user.js";
import { titleSchema } from "./schema/title.js";
import {
    alreadySignedInRedirectController,
    signinController,
    signinFormController,
    signinRedirectController,
    signoutController,
} from "./controllers/sessions.js";
import { signinSchema } from "./schema/signin.js";
import { withSession } from "./middleware/session.js";
import { requireGuest, requirePermission, requireUser } from "./middleware/access.js";
import { withItem, withList } from "./middleware/resources.js";
import { canUseList } from "./tools/permissions.js";

const validateNewUser = withValidation(userSchema, signupFormController);
const validateSignin = withValidation(signinSchema, signinFormController);
const validateNewList = withValidation(titleSchema, listsController);
const validateNewItem = withValidation(titleSchema, listController);

const mustBeSignedIn = requireUser(signinRedirectController);
const mustBeSignedOut = requireGuest(alreadySignedInRedirectController);

// Someone else's list is a 404, so nobody can tell it exists
const mayUseList = requirePermission(canUseList, "list");

const app = new Router();

app.use(withLogs);
app.use(withErrors);
app.use(withSession);

app.get("/assets/*", staticController);
app.get("/", homeController);
app.get("/signup", mustBeSignedOut, signupFormController);
app.post("/signup", mustBeSignedOut, validateNewUser, createUserController);
app.get("/signin", mustBeSignedOut, signinFormController);
app.post("/signin", mustBeSignedOut, validateSignin, signinController);
app.post("/signout", signoutController);
app.get("/account", mustBeSignedIn, accountController);
app.post("/lists", mustBeSignedIn, validateNewList, createListController);
app.get("/lists/:listId", mustBeSignedIn, withList, mayUseList, listController);
app.post(
    "/lists/:listId/delete",
    mustBeSignedIn,
    withList,
    mayUseList,
    deleteListController,
);
app.post(
    "/lists/:listId/items",
    mustBeSignedIn,
    withList,
    mayUseList,
    validateNewItem,
    createItemController,
);
app.post(
    "/lists/:listId/items/:itemId/done",
    mustBeSignedIn,
    withList,
    mayUseList,
    withItem,
    updateItemDoneController,
);
app.post(
    "/lists/:listId/items/:itemId/delete",
    mustBeSignedIn,
    withList,
    mayUseList,
    withItem,
    deleteItemController,
);

export function server(request) {
    const url = new URL(request.url);
    const headers = new Headers();
    const ctx = { request, url, data: {}, headers };
    return app.handle(ctx);
}
```


{{<figure src="images/step26-list.webp" alt="The Shopping page with a plain grey delete this list button below the item cards." caption="Each list has a delete button.">}}


Check that a list can be deleted, and that its address is **Not found** afterwards.
Check that **testUser2** can't delete **testUser1**'s lists.
You can try it with the developer tools: change the `action` of the **delete this list** form to a list that isn't yours, and press the button.

## Make the danger clear {#danger}
<!-- Step: Make the delete this list button look dangerous -->

This is the page as in the screenshot above.

The **delete this list** button throws away a whole list and all its items, and it can't be undone.
It looks exactly like the harmless **save** buttons, so nothing warns you before you press it.

A red button is the usual warning.
We already have a red, `--danger`, so this is its third use, and the custom property means the button will always match the error messages.
Wrap the button in a `div` with the class `danger`, so the stylesheet can find it.

**server/views/list.js**
```JavaScript{hl_lines="3-5"}
            </ul>
            ${items.length ? "" : html`<p>Nothing in this list yet. Add an item above.</p>`}
            <div class="danger">
                ${postButton(`/lists/${list.id}/delete`, "delete this list")}
            </div>
        </section>
```


Add this to the end of **public/styles.css**.

```css
/* A button that destroys something looks dangerous */
.danger button {
    color: white;
    background: var(--danger);
    border: none;
    border-radius: 0.25rem;
    padding: 0.25rem 0.75rem;
}
```


`.danger button` matches any button inside an element with the class `danger`.
It gets white text on our red, with no border and slightly rounded corners.

**CSS ideas:** custom properties, used again, and the descendant combinator.

{{<figure src="images/step27-list.webp" alt="The Shopping page after the change. The delete this list button is white text on a dark red background." caption="After: deleting a list is clearly dangerous.">}}


## Conclusion

We have a working app, with no JavaScript in the browser.
Every action is a form that posts, a redirect and a new page.

We added the CSS as we went, one problem at a time.
The layout came first, because a page with no layout is hard to look at, and then we fixed each smaller problem when we were working on the part of the page that it belonged to.
Look at **public/styles.css** again: each rule is there because something on a page needed it.
Some of them, `stack`, `cards` and `row`, are classes that we used in more than one place.

There is plenty left to fix.
The buttons are the browser's default buttons, and a done item looks the same as one that isn't done.
We will come back to these as we work on those parts of the app.

Try using the app for a minute.
Tick an item, press **save**, and notice what happens to the whole page for one small change.

## Challenge: Make it yours

Your app works, but you have made very few design decisions.
You can change anything in **public/styles.css**, and you may add classes in the views if you need to.
Use the same method as the exercise: look at a page, say what is wrong with it, then fix one problem at a time.

Start with changes that need only a few lines.

- Change `--brand` and `--accent` to colours that you like. What else changes? Check that white text on `--brand`, and `--accent` text on `--brand`, are still readable: a contrast checker will tell you the ratio, and you want at least 4.5 to 1.
- Give the footer a background, using the brand colour.
- Make the current page's link in the header look different. The server already marks it with `aria-current="page"`.
- Make the cards on the lists page respond to the mouse and to the keyboard.
- Give the fields and buttons some padding and a border of your own.

Then try something harder.

- Make a done item look different from one that isn't done.
- Make the whole of each list card clickable, not just the title.
- Give the app a dark theme.
- Check that the app works on a narrow screen, and fix what doesn't.

> If you make changes, keep them on a separate git branch, so that your code is the same as the starting point of the next exercise.

[home]: http://localhost:8000
[sign in]: http://localhost:8000/signin
[lists]: http://localhost:8000/
[deno starter]: https://github.com/CTEC3705/deno-starter
[list 1]: http://localhost:8000/lists/1
[list 99]: http://localhost:8000/lists/99
