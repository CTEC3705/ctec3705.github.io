---
type: exercise
title: List items
weight: 2
author: Dr Graeme Stuart
---

In this exercise, each list gets *items*.
Users can add items to a list, tick them off as done with a checkbox, and delete items or a whole list.

<!--more-->

This exercise carries on from [A basic server][basic server], where we built pages for a user's lists.
Start from your own code as you left it at the end of that exercise.

We will add CSS the same way as before: when something on the page gets in the way, we fix that one problem.

{{<figure src="images/step18-list.webp" alt="The Shopping page at the end of the previous exercise. It has an all lists link and the heading Shopping, and nothing else: no items yet." caption="The list page at the start of this exercise.">}}


## Learning objectives

By the end of this exercise you should be able to:

- Model items that belong to a list, with foreign keys and seed data
- Show the items in a list, and let users add items with a form
- Pull a repeated piece of markup into a partial when it is used a second time
- Store whether an item is done, and let users change it with a checkbox and a save button
- Let users delete items and lists, reusing the `postButton` partial
- Finish a feature with a short CSS step that fixes one problem with its layout or colour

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

We now have a working todo app, with no JavaScript in the browser.
Users have their own lists, and each list has items that can be added, ticked off and deleted.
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

[basic server]: ../a-basic-server/
