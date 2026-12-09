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
- Write a small stylesheet with custom properties, and add to it one page at a time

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

## A small stylesheet {#stylesheet}
<!-- Step: Add a small stylesheet -->

The starter has no CSS, so every page looks like a default browser page.
We will fix that before we build anything else.
The starter already serves everything in the **public** folder from `/assets/`, so a stylesheet needs no new route.
Create **public/styles.css**.

**public/styles.css**
```css{hl_lines="1-145"}
/* Start from the same box model everywhere, and take out the browser's default gaps */
*,
*::before,
*::after {
    box-sizing: border-box;
}

body,
h1,
p,
ul {
    margin: 0;
}

/* Form controls use the page font, not the browser's own */
input,
button {
    font: inherit;
}

/* Every colour, space and size we use is named here, so we can change it in one place */
:root {
    --text: #222222;
    --muted: #555555;
    --background: #f4f4f5;
    --surface: #ffffff;
    --border: #cccccc;
    --highlight: #d9480f;
    --highlight-wash: #fbd9c9;
    --danger: #9b1c1c;

    --space-s: 0.5rem;
    --space-m: 1rem;
    --space-l: 2rem;
    --radius: 0.5rem;
    --font: system-ui, sans-serif;
}

body {
    font-family: var(--font);
    line-height: 1.5;
    color: var(--text);
    background: var(--background);
}

h1 {
    font-size: 2rem;
    font-weight: 500;
}

a {
    color: inherit;
    text-decoration-color: var(--highlight);
    text-decoration-thickness: 2px;
}

input:is(:not([type]), [type="password"]) {
    padding: var(--space-s);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    background: var(--surface);
    color: inherit;
}

input[aria-invalid="true"] {
    border-color: var(--danger);
}

button {
    padding-block: 0.25rem;
    padding-inline: var(--space-m);
    border: 1px solid var(--highlight);
    border-radius: var(--radius);
    background: var(--surface);
    color: inherit;
    cursor: pointer;
}

/* Anything you can tab to gets a highlight outline */
:focus-visible {
    outline: 2px solid var(--highlight);
    outline-offset: 2px;
}

[id$="-error"] {
    color: var(--danger);
}

/* The page is a column at least as tall as the window.
   Main grows to fill it, so the footer stays at the bottom */
body {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

body > * {
    padding: var(--space-s) var(--space-m);
}

body > header,
body > footer {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: var(--space-m);
    background: var(--surface);
    border-block: 1px solid var(--border);
}

main {
    flex-grow: 1;
    width: 100%;
    max-width: 50rem;
    margin-inline: auto;
    padding-block: var(--space-l);
}

nav {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: var(--space-m);
}

nav a[aria-current="page"] {
    text-decoration-thickness: 4px;
}

#flash {
    border-inline-start: 4px solid var(--highlight);
    background: var(--highlight-wash);
}

/* Sign in and sign up: the labels, fields and button stack in a narrow column */
.auth {
    display: grid;
    gap: var(--space-s);
    max-width: 24rem;
}

.auth button {
    justify-self: start;
}
```


The file has these parts.

- A few resets. `box-sizing: border-box` makes widths include padding and borders, the margins we don't want are removed and form controls use the page font.
- A set of [custom properties][custom properties] on `:root`. Every colour, space and size that we use later is named here, so we can change it in one place. The highlight colour is `--highlight`.
- Rules for the elements on every page: the body, headings, links, fields, buttons and the focus outline. The `[id$="-error"]` rule colours any element whose `id` ends with `-error`, which is how our forms mark their error messages.
- The shape of the page. The body is a column at least as tall as the window, `main` grows to fill it so the footer stays at the bottom, and `main` is centred with a maximum width.
- A rule each for the nav, the flash message and the `auth` class that we meet below.

Link the stylesheet from the layout.

**server/views/layout.js**
```JavaScript{hl_lines="16"}
import { html } from "../tools/html.js";
import { postButton } from "./partials/postButton.js";

export function layout(content, ctx) {
    const { data, url, user } = ctx;
    const title = data.title ?? "Home";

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
                    <a href="/">Home</a>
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


The sign in and sign up forms are the only forms we have, and we want their labels, fields and button to stack in a narrow column.
Give both forms a class, `auth`, and the stylesheet has a rule for it.

**server/views/signin.js**
```JavaScript{hl_lines="11"}
import { html } from "../tools/html.js";

export function signinView(ctx) {
    const { data: { errors, values } } = ctx;
    return html`
        <section>
            <header>
                <h1>Sign in</h1>
                <p>Don't have an account? <a href="/signup">sign up</a> to gain access.</p>
            </header>
            <form method="POST" class="auth">
                <span id="credentials-error">${errors?.credentials ?? ""}</span>
                <label for="username">Username</label>
                <input id="username" name="username" autocomplete="username" value="${values
                    ?.username ?? ""}"
                    aria-describedby="credentials-error username-error" aria-invalid="${Boolean(
                        errors?.username,
                    )}">
                <span id="username-error">${errors?.username ?? ""}</span>
                <label for="password">Password</label>
                <input id="password" type="password" name="password" autocomplete="current-password"
                    aria-describedby="credentials-error password-error" aria-invalid="${Boolean(
                        errors?.password,
                    )}">
                <span id="password-error">${errors?.password ?? ""}</span>
                <button>sign in</button>
            </form>
        </section>
    `;
}
```


**server/views/signup.js**
```JavaScript{hl_lines="11"}
import { html } from "../tools/html.js";

export function signupView(ctx) {
    const { data: { errors, values } } = ctx;
    return html`
        <section>
            <header>
                <h1>Sign up</h1>
                <p>Already have an account? <a href="/signin">sign in</a> to gain access.</p>
            </header>
            <form method="POST" class="auth">
                <label for="username">Username</label>
                <input id="username" name="username" autocomplete="username" value="${values
                    ?.username ?? ""}"
                    aria-describedby="username-error" aria-invalid="${Boolean(errors?.username)}">
                <span id="username-error">${errors?.username ?? ""}</span>
                <label for="password">Password</label>
                <input id="password" type="password" name="password" autocomplete="new-password"
                    aria-describedby="password-error" aria-invalid="${Boolean(errors?.password)}">
                <span id="password-error">${errors?.password ?? ""}</span>
                <button>sign up</button>
            </form>
        </section>
    `;
}
```


Visit [http://localhost:8000/signin][sign in].

{{<figure src="images/signin-styled.webp" alt="The sign in page with styles. The header and footer are white bars, the page is a light grey and the username and password fields are stacked above an outlined sign in button." caption="The same page with a stylesheet.">}}


Check that the sign in page and the sign up page look like this.
Open your browser's developer tools and look at the **Network** tab: `styles.css` should load with a status of `200`.
Resize the window and see how the header wraps.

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
In the layout, rename the site from "Home" to "Lists", give the brand link a class, and add a lists link to the nav for signed-in users.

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
                    <a href="/" class="brand">Lists</a>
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


The brand link gets a rule of its own. Add this to the end of **public/styles.css**.

```css
.brand {
    font-size: 1.5rem;
    font-weight: 600;
    text-decoration: none;
}
```


Check that visiting [http://localhost:8000/][lists] when you are signed out takes you to the sign in page, and that when you are signed in you see the **Your lists** heading, with a bigger **Lists** at the left of the header.

{{<figure src="images/lists-stub.webp" alt="The lists page for testUser1. It has a Your lists heading and a short sentence, and nothing else. The header has a large Lists brand on the left and lists, account and sign out on the right." caption="The lists page is a heading for now.">}}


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

{{<figure src="images/lists-bullets.webp" alt="The lists page with two links under the heading, Shopping and Coursework, in a default bullet list." caption="The lists are a plain bullet list of links.">}}


The links go to pages that don't exist yet.
Click one.

{{<figure src="images/list-not-found.webp" alt="A page with a Not found heading and the sentence The requested resource was not found." caption="A list has no page yet, so the link leads to Not found.">}}


Check that **testUser1** sees **Shopping** and **Coursework**, and that **testUser2** sees only **Weekend**.

## Styling the lists {#style-lists}
<!-- Step: Style the lists -->

A bullet list is not a good way to show things we want people to click.
Give each part of the view a class: a `stack` for the section, `lists` for the list and `empty` for the message.

**server/views/lists.js**
```JavaScript{hl_lines="6 11 16"}
import { html } from "../tools/html.js";

export function listsView(ctx) {
    const { data: { lists } } = ctx;
    return html`
        <section class="stack">
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul class="lists">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p class="empty">You have no lists yet.</p>`}
        </section>
    `;
}
```


Add the rules to the end of **public/styles.css**.

```css
/* A section lays out its children in a column with a gap between them */
.stack {
    display: grid;
    gap: var(--space-m);
}

.lists {
    display: grid;
    gap: var(--space-s);
    padding: 0;
    list-style: none;
}

.lists a {
    display: block;
    padding: var(--space-s) var(--space-m);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    background: var(--surface);
}

.empty {
    color: var(--muted);
}
```


- `.stack` is a [grid][grid] with a gap, so the children of a section are in a column with space between them. We will use it on each page that we build.
- `.lists` removes the bullets and padding and puts a gap between the links.
- `.lists a` makes each link a block, so the whole row can be clicked, with a border and padding like a card.

{{<figure src="images/lists-cards.webp" alt="The lists page with two white cards, one for each list, with their titles underlined inside them." caption="Each list is a card.">}}


Check that the whole width of a card is a link.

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
        <section class="stack">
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

{{<figure src="images/list-title.webp" alt="The page for the Shopping list. A small all lists link is above the heading Shopping." caption="A list's page has its title and a link back.">}}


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

{{<figure src="images/list-other-user.webp" alt="The Not found page, as seen by testUser2 asking for a list that belongs to testUser1." caption="Other people's lists are Not found.">}}


Check that **testUser2** gets **Not found** for list 1, can open list 3, and that **testUser1** can still open lists 1 and 2.

## Creating a list {#create-list}
<!-- Step: Let users create lists -->

Add a form to the lists page where a user can name a new list.
It posts to `/lists`, and it is a row of a label, a field and a button.

**server/views/lists.js**
```JavaScript{hl_lines="16-21"}
import { html } from "../tools/html.js";

export function listsView(ctx) {
    const { data: { lists } } = ctx;
    return html`
        <section class="stack">
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul class="lists">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p class="empty">You have no lists yet. Create one below.</p>`}
            <form id="new-list" class="add" method="POST" action="/lists">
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


The form is a row. Add this to the end of **public/styles.css**.

```css
/* A form to add something: the field takes whatever room the label and button leave */
.add {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: var(--space-s);
}

.add input {
    flex: 1 1 12rem;
}
```


The field takes whatever room the label and the button leave.
`flex: 1 1 12rem` lets it grow and shrink from a starting width of `12rem`, and `flex-wrap` moves the button onto its own line when the window is too narrow.

Create a list called **Holiday**.

{{<figure src="images/list-created.webp" alt="The page for the new Holiday list. A pink message bar under the header says List 'Holiday' created." caption="A new list is created, and the flash message says so.">}}


Check that the new list appears on the lists page.

Now press **create list** with the field left empty, and go back to the lists page.

{{<figure src="images/lists-blank-title.webp" alt="The lists page with a thin white card with no text between the Holiday list and the form." caption="A list with no title is an empty card that can't be clicked.">}}


Nothing checks the title.
Run `deno task db:reset` to get rid of the unnamed list.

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
        <section class="stack">
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul class="lists">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p class="empty">You have no lists yet. Create one below.</p>`}
            <form id="new-list" class="add" method="POST" action="/lists">
                <label for="new-list-title">New list</label>
                <input id="new-list-title" name="title" autocomplete="off"
                    value="${values?.title ?? ""}"
                    aria-describedby="new-list-error" aria-invalid="${Boolean(errors?.title)}">
                <button>create list</button>
                <span id="new-list-error" class="field-error">${errors?.title ?? ""}</span>
            </form>
        </section>
    `;
}
```


- `value` puts the text the user typed back into the field.
- `aria-invalid` marks the field as invalid, and the stylesheet already gives an invalid field a red border.
- `aria-describedby` points to the message, so a screen reader reads the message with the field.
- The message goes in a `span` with a class, `field-error`, so it can be given a row of its own.

Add this to the end of **public/styles.css**.

```css
/* The error message goes on a row of its own, under the field and the button */
.add .field-error {
    flex-basis: 100%;
}
```


{{<figure src="images/lists-title-error.webp" alt="The lists page after pressing create list with an empty field. The field has a red border and a red message, Title is a required field, is under it." caption="An empty title is refused, with a message next to the field.">}}


Check that an empty title shows the message and gives a `400` status in the **Network** tab, that a title of 101 characters is refused and a title of 100 is not, and that **Holiday** can still be created.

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

**server/views/list.js**
```JavaScript{hl_lines="4 11-16"}
import { html } from "../tools/html.js";

export function listView(ctx) {
    const { data: { list, items } } = ctx;
    return html`
        <section class="stack">
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            <ul>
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

{{<figure src="images/items-bullets.webp" alt="The Shopping page with Milk, Bread and Apples in a bullet list." caption="The items of a list.">}}


Check that each list shows its own items.
Lists made with the form have no items, and say so.

## Styling the items {#style-items}
<!-- Step: Style the list of items -->

The items need the same treatment as the lists.
Give the list the class `items` and the message the class `empty`.

**server/views/list.js**
```JavaScript{hl_lines="11 16"}
import { html } from "../tools/html.js";

export function listView(ctx) {
    const { data: { list, items } } = ctx;
    return html`
        <section class="stack">
            <header>
                <p><a href="/">all lists</a></p>
                <h1>${list.title}</h1>
            </header>
            <ul class="items">
                ${items.map((item) => html`
                    <li>${item.title}</li>
                `)}
            </ul>
            ${items.length ? "" : html`<p class="empty">Nothing in this list yet.</p>`}
        </section>
    `;
}
```


The rule that we wrote for the lists is just what the items need, so share it.
Change the rule for `.lists` in **public/styles.css**.

**public/styles.css**
```css{hl_lines="1-2"}
.lists,
.items {
    display: grid;
    gap: var(--space-s);
    padding: 0;
    list-style: none;
}
```


{{<figure src="images/items-grid.webp" alt="The Shopping page with Milk, Bread and Apples in a column with no bullets." caption="The items have no bullets.">}}


Check that the items have no bullets and that the **Nothing in this list yet** message has the same grey colour as the one on the lists page.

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
        <form id="${id}" class="add" method="POST" action="${action}">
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


Use it in the lists page, where the form was, and the lists page should look and work exactly as before.

**server/views/lists.js**
```JavaScript{hl_lines="2 18-25"}
import { html } from "../tools/html.js";
import { titleForm } from "./partials/titleForm.js";

export function listsView(ctx) {
    const { data: { lists, errors, values } } = ctx;
    return html`
        <section class="stack">
            <header>
                <h1>Your lists</h1>
                <p>Open a list to add items and tick them off.</p>
            </header>
            <ul class="lists">
                ${lists.map((list) => html`
                    <li><a href="/lists/${list.id}">${list.title}</a></li>
                `)}
            </ul>
            ${lists.length ? "" : html`<p class="empty">You have no lists yet. Create one below.</p>`}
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
        <section class="stack">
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
            <ul class="items">
                ${items.map((item) => html`
                    <li>${item.title}</li>
                `)}
            </ul>
            ${items.length ? "" : html`<p class="empty">Nothing in this list yet. Add an item above.</p>`}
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


{{<figure src="images/item-added.webp" alt="The Shopping page after adding Eggs. A pink message bar says Added 'Eggs', and a new item form is above the list of items." caption="A new item is added, and the flash message says so.">}}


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
        <section class="stack">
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
            <ul class="items">
                ${items.map((item) => html`
                    <li>
                        <label>
                            <input type="checkbox" ${item.done ? "checked" : ""} disabled>
                            ${item.title}
                        </label>
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p class="empty">Nothing in this list yet. Add an item above.</p>`}
        </section>
    `;
}
```


Rebuild the database.

```bash {linenos=false}
deno task db:reset
```

{{<figure src="images/items-done-disabled.webp" alt="The Shopping page with Milk, Bread and Apples, each with a small checkbox. Only Bread's checkbox is ticked, and all three are greyed out." caption="The checkboxes show which items are done.">}}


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
        <section class="stack">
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
            <ul class="items">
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
            ${items.length ? "" : html`<p class="empty">Nothing in this list yet. Add an item above.</p>`}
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


{{<figure src="images/items-save-buttons.webp" alt="The Shopping page. Each item has a checkbox, its title and a save button after it, on one line." caption="Every item has a save button.">}}


Check that you can tick **Milk**, press **save** and see that it is done, and that you can untick it again.
Tick a checkbox and leave the page without saving. What happens when you come back?
Check that **testUser2** gets **Not found** for [http://localhost:8000/lists/1][list 1].

## Styling each item {#style-item}
<!-- Step: Style each item as a card -->

The items need to look like items.
Give each item a class, `item`, and the server adds `done` when the item is done.
Wrap the title in a `span`, so that we can style it, and give the form a class, `toggle`.

**server/views/list.js**
```JavaScript{hl_lines="22-23 26"}
import { html } from "../tools/html.js";
import { titleForm } from "./partials/titleForm.js";

export function listView(ctx) {
    const { data: { list, items, errors, values } } = ctx;
    return html`
        <section class="stack">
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
            <ul class="items">
                ${items.map((item) => html`
                    <li class="${item.done ? "item done" : "item"}">
                        <form class="toggle" method="POST" action="/lists/${list.id}/items/${item.id}/done">
                            <label>
                                <input type="checkbox" name="done" ${item.done ? "checked" : ""}>
                                <span class="title">${item.title}</span>
                            </label>
                            <button>save</button>
                        </form>
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p class="empty">Nothing in this list yet. Add an item above.</p>`}
        </section>
    `;
}
```


Add the rules to the end of **public/styles.css**.

```css
input[type="checkbox"] {
    accent-color: var(--highlight);
}

.item {
    padding: var(--space-s) var(--space-m);
    border: 1px solid var(--border);
    border-inline-start: 4px solid var(--highlight);
    border-radius: var(--radius);
    background: var(--surface);
    overflow-wrap: anywhere;
}

/* The checkbox and title fill the row, which pushes the button to the end */
.toggle {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: var(--space-s);
}

.toggle label {
    flex-grow: 1;
}

/* A done item is greyed out and crossed out */
.item.done {
    border-inline-start-color: var(--muted);
}

.item.done .title {
    color: var(--muted);
    text-decoration: line-through;
}
```


- `accent-color` colours the checkbox with our highlight colour.
- `.item` is a card with a bar down its left edge. `overflow-wrap: anywhere` lets a very long word break instead of making the card too wide.
- `.toggle` is a row. The `label` grows to fill it, which pushes the button to the end.
- A done item gets a grey bar and a grey title with a line through it.

Tick **Milk** and press **save**.

{{<figure src="images/items-cards.webp" alt="The Shopping page with a message bar saying 'Milk' is done. Milk and Bread are cards with grey left edges and crossed-out titles, and Apples has an orange left edge. Each card has a save button at its right." caption="Each item is a card, and done items are crossed out.">}}


Check that **Milk** is crossed out only after you press save.
The server decides how an item looks, so the page has to be loaded again before the card changes.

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
        <section class="stack">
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
            <ul class="items">
                ${items.map((item) => html`
                    <li class="${item.done ? "item done" : "item"}">
                        <form class="toggle" method="POST" action="/lists/${list.id}/items/${item.id}/done">
                            <label>
                                <input type="checkbox" name="done" ${item.done ? "checked" : ""}>
                                <span class="title">${item.title}</span>
                            </label>
                            <button>save</button>
                        </form>
                        ${postButton(`/lists/${list.id}/items/${item.id}/delete`, "delete")}
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p class="empty">Nothing in this list yet. Add an item above.</p>`}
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


The card is now a row with the form and a button, so change the rules for `.item` and `.toggle` in **public/styles.css**.

**public/styles.css**
```css{hl_lines="2-4"}
.item {
    display: flex;
    align-items: center;
    gap: var(--space-s);
    padding: var(--space-s) var(--space-m);
    border: 1px solid var(--border);
    border-inline-start: 4px solid var(--highlight);
    border-radius: var(--radius);
    background: var(--surface);
    overflow-wrap: anywhere;
}
```


**public/styles.css**
```css{hl_lines="2"}
.toggle {
    flex-grow: 1;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: var(--space-s);
}
```


{{<figure src="images/items-delete-buttons.webp" alt="The Shopping page with three item cards. Each has a save button and a delete button together at its right edge." caption="Each item has a delete button.">}}


Check that you can delete an item, and that the flash message names it.
Check that the other buttons still work.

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


Put a button at the bottom of the list page, in a `div` with a class, `danger`.

**server/views/list.js**
```JavaScript{hl_lines="36-38"}
import { html } from "../tools/html.js";
import { postButton } from "./partials/postButton.js";
import { titleForm } from "./partials/titleForm.js";

export function listView(ctx) {
    const { data: { list, items, errors, values } } = ctx;
    return html`
        <section class="stack">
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
            <ul class="items">
                ${items.map((item) => html`
                    <li class="${item.done ? "item done" : "item"}">
                        <form class="toggle" method="POST" action="/lists/${list.id}/items/${item.id}/done">
                            <label>
                                <input type="checkbox" name="done" ${item.done ? "checked" : ""}>
                                <span class="title">${item.title}</span>
                            </label>
                            <button>save</button>
                        </form>
                        ${postButton(`/lists/${list.id}/items/${item.id}/delete`, "delete")}
                    </li>
                `)}
            </ul>
            ${items.length ? "" : html`<p class="empty">Nothing in this list yet. Add an item above.</p>`}
            <div class="danger">
                ${postButton(`/lists/${list.id}/delete`, "delete this list")}
            </div>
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


The button should look dangerous. Add this to the end of **public/styles.css**.

```css
.danger button {
    border-color: var(--danger);
    color: var(--danger);
}
```


{{<figure src="images/list-delete-button.webp" alt="The Shopping page with a red outlined delete this list button below the item cards." caption="Deleting a list is a red button.">}}


Check that a list can be deleted, and that its address is **Not found** afterwards.
Check that **testUser2** can't delete **testUser1**'s lists.
You can try it with the developer tools: change the `action` of the **delete this list** form to a list that isn't yours, and press the button.

## Conclusion

We have a working app, with no JavaScript in the browser.
Every action is a form that posts, a redirect and a new page.
You have used all of this before, and we have added a stylesheet as we went.

It is worth looking at the stylesheet again.
It has names for its colours and sizes, rules for the elements on every page, and a rule or two for each part of the app that we built.
Every page loads the same file.

Try using the app for a minute.
Tick an item, press **save**, and notice what happens to the whole page for one small change.

## Challenge: Make it yours

Your app works, but you still haven't made any design decisions.
Spend some time on the CSS.
You can change anything in **public/styles.css**, and you may add to the classes in the views if you need to.

Start with changes that need only a few lines.

- Change `--highlight` to a colour that you like. What else changes?
- Change the font, the spacing or the radius of the corners by changing a custom property.
- Make the list cards respond to the mouse and to the keyboard.
- Style the flash message, the footer or the header differently.
- Make the delete buttons for items look different from the save buttons.
- Check that the app works on a narrow screen, and fix what doesn't.

Then try something harder.

- Animate the flash message when a page loads.
- Make a new item stand out in some way, so that you can see which one you just added.
- Give the app a dark theme.
- Choose a design for the done items that is different from a line through the title. Is it still readable?
- Reorganise **public/styles.css** so that its rules have a sensible order, and add comments that will help you in a month's time.

If you add motion, think about people who have asked their system to reduce it.

> If you make changes, keep them on a separate git branch, so that your code is the same as the starting point of the next exercise.

[home]: http://localhost:8000
[sign in]: http://localhost:8000/signin
[lists]: http://localhost:8000/
[deno starter]: https://github.com/CTEC3705/deno-starter
[list 1]: http://localhost:8000/lists/1
[list 99]: http://localhost:8000/lists/99
[custom properties]: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
[grid]: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
