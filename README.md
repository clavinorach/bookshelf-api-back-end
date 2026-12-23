# Bookshelf REST API

An educational Node.js REST API for storing and managing a personal reading list. The Hapi server exposes CRUD operations, input validation, and optional filters. Records are kept in memory for the duration of the running process.

## Stack

Node.js · @hapi/hapi · nanoid · ESLint · Postman

## Quick start

```bash
npm ci
npm start
```

The service listens on `http://localhost:9000`.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | /books | Create a book |
| GET | /books | List books; optional name, reading, finished filters |
| GET | /books/{id} | Retrieve book details |
| PUT | /books/{id} | Update a book |
| DELETE | /books/{id} | Delete a book |

Example request body for POST and PUT:

```json
{
  "name": "Demo Book",
  "year": 2026,
  "author": "Example Author",
  "summary": "Example summary",
  "publisher": "Demo Press",
  "pageCount": 100,
  "readPage": 20,
  "reading": true
}
```

## Verification

The included Postman collection covers the assignment's mandatory and optional API requests. Local smoke testing on December 23, 2026 verified create, list/filter, retrieve, update, delete, and a 404 for the deleted record. The canonical detail/update/delete routes were corrected from `/notes/{id}` to `/books/{id}`, and the detail response no longer references an undefined variable.

This is a learning project, not a production service; data is not persistent and authentication is not implemented.
