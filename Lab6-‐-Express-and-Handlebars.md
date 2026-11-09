# Web Application with Express and Handlebars

## Setup

Before starting, install the required packages:

```bash
npm install express hbs
```

After creating the Express application, remember to configure Handlebars as the view engine:

```js
app.set('view engine', 'hbs');
```

## To-Do Management

Using **Express** in Node.js and **Handlebars**, create a web application to display a collection of to-dos stored in memory using an array.

Each to-do must have the following properties:

- `id` — a unique identifier.
- `text` — a string containing the to-do's text.

The application must display **HTML pages rendered with Handlebars**.

### Initial Data

Initialize the array with these three to-dos:

```js
const todos = [
  { id: 1, text: "Study Express" },
  { id: 2, text: "Learn Handlebars" },
  { id: 3, text: "Build a web application" }
];
```

### Required Operations

| HTTP Method | Path | Description |
|---|---|---|
| GET | `/` | Displays the home page, including a link to the list of to-dos. |
| GET | `/todos` | Displays all to-dos. Supports a query string parameter `limit` to restrict the number of to-dos displayed. |
| GET | `/todos/:id` | Displays the to-do with the specified `id`. |

### Required Views

Create the following Handlebars views:

- **Home:** displays the application title and a link to `/todos`.
- **To-do list:** displays the to-dos, with a link to each to-do's details.
- **To-do details:** displays the selected to-do's `id` and `text`, with a link back to the list.
- **Error:** displays a meaningful error message.

### Additional Requirements

- The server must run on **port 3000**.
- To-dos must be stored **in memory**, using an array, without a database.
- All content and error pages must be rendered as **HTML using Handlebars**.
- If a to-do does not exist, return HTTP status **404** and display **“To-do not found”**.
- If provided, `limit` must be a positive integer. Otherwise, return HTTP status **400** and display **“Invalid limit”**.
- If `limit` is omitted, display all to-dos.
- If `limit` exceeds the number of available to-dos, display all available to-dos.
- **Forms and to-do creation are outside the scope of this exercise.**

### Example Requests

- `GET /` — displays the home page.
- `GET /todos` — displays all three to-dos.
- `GET /todos?limit=2` — displays the first two to-dos.
- `GET /todos/1` — displays the details of “Study Express”.
- `GET /todos/99` — displays a “To-do not found” error page.
