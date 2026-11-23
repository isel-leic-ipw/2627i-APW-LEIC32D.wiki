# Web Application with Express and Handlebars

## Setup

Install the required packages:

```bash
npm install express hbs
```

Configure Handlebars as the view engine and enable HTML form processing:

```js
app.set('view engine', 'hbs');
app.use(express.urlencoded({ extended: false }));
```

## To-Do Management

Using **Express** in Node.js and **Handlebars**, create a web application to display and create to-dos stored in memory using an array.

Each to-do must have the following properties:

- `id` — a unique identifier.
- `text` — a string containing the to-do's text.

### Initial Data

```js
const todos = [
  { id: 1, text: "Study Express" },
  { id: 2, text: "Learn Handlebars" },
  { id: 3, text: "Build a web application" }
];
```

---

# Part 1 — Basic To-Do Application

Implement the basic functionality of the application.

**Assume all requests contain valid data and the requested to-dos exist. Error handling is not required.**

## Required Operations

| HTTP Method | Path | Description |
|---|---|---|
| GET | `/` | Displays the home page with a link to the to-do list. |
| GET | `/todos` | Displays all to-dos, optionally restricted by the `limit` query parameter. |
| GET | `/todos/new` | Displays a form to create a new to-do. |
| POST | `/todos` | Creates a to-do using the request body and redirects to `/todos`. |
| GET | `/todos/:id` | Displays the details of a specific to-do. |

## Required Views

Create the following Handlebars views:

- **Home:** application title and link to the to-do list.
- **To-do list:** displays to-dos with links to their details and to the creation form.
- **To-do details:** displays the selected to-do's `id` and `text`, with a link back to the list.
- **Create to-do:** HTML form with a text input named `text` and a submit button.

## Notes

- If `limit` is omitted or exceeds the number of to-dos, display all available to-dos. Otherwise, display the first `limit` to-dos.
- Each new to-do must receive a unique, automatically generated integer `id` and be added to the array.
- The creation form must submit `text` in the **HTTP request body**, using `application/x-www-form-urlencoded`.
- After creation, redirect to `/todos` using **HTTP 303 (See Other)**.

## Example Requests

| Request | Expected Result |
|---|---|
| `GET /` | Displays the home page. |
| `GET /todos` | Displays all three initial to-dos. |
| `GET /todos?limit=2` | Displays the first two to-dos. |
| `GET /todos?limit=10` | Displays all three initial to-dos. |
| `GET /todos/1` | Displays "Study Express". |
| `GET /todos/new` | Displays the creation form. |
| `POST /todos` with `text=Learn Node.js` in the request body | Creates a to-do and redirects to `/todos`. |

### Example POST Request

```http
POST /todos HTTP/1.1
Content-Type: application/x-www-form-urlencoded

text=Learn+Node.js
```

---

# Part 2 — Error Handling and Validation

Extend the application from **Part 1** to validate requests and handle errors.

## Required View

Create an additional Handlebars view:

- **Error:** displays an error message and a link back to the to-do list.

## Validation Rules

- **Invalid to-do:** if the requested to-do does not exist, return **HTTP 404** with "To-do not found".
- **Invalid limit:** if `limit` is not a positive integer, return **HTTP 400** with "Invalid limit".
- **Invalid text:** if `text` in the request body is missing, empty, or contains only whitespace, return **HTTP 400** with "Invalid to-do text". Do not create the to-do.

All errors must be displayed using the Handlebars error view.

## Example Requests

| Request | Expected Result |
|---|---|
| `GET /todos/99` | HTTP 404 — "To-do not found". |
| `GET /todos?limit=0` | HTTP 400 — "Invalid limit". |
| `GET /todos?limit=-2` | HTTP 400 — "Invalid limit". |
| `GET /todos?limit=abc` | HTTP 400 — "Invalid limit". |
| `GET /todos?limit=1.5` | HTTP 400 — "Invalid limit". |
| `POST /todos` with `text=` in the request body | HTTP 400 — "Invalid to-do text". |
| `POST /todos` with whitespace-only `text` in the request body | HTTP 400 — "Invalid to-do text". |
| `POST /todos` without `text` in the request body | HTTP 400 — "Invalid to-do text". |

---

## General Notes

- The server must run on **port 3000**.
- Store all to-dos **in memory**, without a database.
- Render all pages, including errors, using **Handlebars**.
- Editing and deleting to-dos are **outside the scope** of this exercise.