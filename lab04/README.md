# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Nachon inthachan |
| **Nickname** | Toh |
| **Student ID** | 692115012 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| _add one row for each of your routes_ | |

GET /api/shop      200, returns shop information

GET /api/menu.     200, returns all 9 menu items

GET /api/menu?category=dessert.    200, returns only dessert items

GET /api/menu/:id.      200, returns one menu item; 404 if not found

POST /api/orders.       201, creates a new order; 400 if the input is invalid

GET /api/orders.        200, returns all current orders

DELETE /api/orders/:id. 204, deletes an order; 404 if not found

Other /api routes.      404, returns an error message

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._



![My Kad Café order page](screenshot.png)



## What I learned today

I learned that HTTP status code 400 means the client sent invalid data, while 404 means the requested resource or route could not be found. I also learned that orders disappear after restarting the server because they are stored in an array in memory instead of a permanent database.

## AI-use statement

I used ChatGPT (OpenAI) to help understand and I reviewed and tested my code while completing the lab.
