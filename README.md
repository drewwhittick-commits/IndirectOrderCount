# Office Supply Count

A mobile-friendly web app for taking stock of office supplies. It walks you through the office one location at a time (all of upstairs, then all of downstairs), asks how many of each item you have, compares that to the item's par, and builds an order list grouped by supplier.

It's a single `index.html` file with no build step and no dependencies.

## How it works

- **Count by location.** Items are grouped by where they're kept, so you only change floors once.
- **Par check.** An item needs ordering when the amount on hand is **at or below** its par. Example: par is 1 box; 3 boxes on hand means no order, 1 box means order.
- **Items not on the par system** ("Ask Josefina", "Ask CSR", "Judgement call", or no par set) get a yes/no question: *Do we need to order more? If so, how many?*
- **Order list.** At the end you get what to order and how many, grouped by supplier (Amazon, Costco), with a full count showing on hand − par for every item. Suggested quantities can be edited, and **Copy order list** puts it on your clipboard.
- **Adjust pars.** From the main page, pick an item, enter a new par, and choose eaches or packs. Adjusted items can be reset to their original par.
- **Progress is saved** in the browser, so you can pause a count and pick it back up.

## Run it

Open `index.html` in any browser. That's it.

## Publish with GitHub Pages

1. Create a new repository on GitHub and upload `index.html` and `README.md` (or push them with git).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute, the app is live at `https://<your-username>.github.io/<repo-name>/`.

On a phone, open that link and use **Add to Home Screen** to launch it like an app.

## Where data is stored

When hosted on GitHub Pages (or opened as a file), counts and adjusted pars are stored in the browser's local storage. They stay on that device and browser only, and clearing browser data removes them. Each device keeps its own adjusted pars.

## Editing the item list

Items, locations, and default pars are defined near the top of the `<script>` in `index.html`:

- `STOPS` sets the walking order of locations.
- `ITEMS` lists each item with its location (`s`), supplier (`sup`), and either a par (`type:"par"`, `par`, `unit`, `step`) or a reason it isn't on the par system (`type:"ask"`, `why`).

Items are asked in the order they appear in `ITEMS`, so keep each location's items together.
