# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Nachon inthachan |
| **Nickname** | toh |
| **Student ID** | 692115012 |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |

|`/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `items` |
| `/menu/:id` | `item.ejs` | `title`, `item` |
| `/about` | `about.ejs` | `title`, `shop` |
| Other addresses | `404.ejs` | `title` |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](Screenshot 2569-12-27 at 20.41.17.png)

## What I learned today

`<% %>` runs JavaScript, while `<%= %>` displays escaped text. `<%- %>` displays unescaped content, which is useful for including partials. Partials let us reuse code like headers and footers across pages.

## AI-use statement

I used ChatGPT to help me understand the Lab 5 instructions, explain Express routes and EJS syntax, and troubleshoot coding errors. I reviewed the suggested code and tested my implementation myself.