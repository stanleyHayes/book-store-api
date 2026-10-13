# book-store-api

book store api is an application containing JavaScript. The checked-in dependency manifests use Express, MongoDB via Mongoose, GraphQL. Source modules cover `author`, `book`.

## Repository layout

- `models/` — 2 tracked file(s); source examples: `models/author.js`, `models/book.js`.
- `schema/` — 1 tracked file(s); source examples: `schema/schema.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/book-store-api.git
cd book-store-api
```

### Node package: `package.json`

Use Node.js and npm.

```sh
npm install
```

- `npm run dev` — runs the declared `dev` script (`nodemon index.js`).
- `npm run start` — runs the declared `start` script (`node index.js`).
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Configuration

The application declares `dotenv`. Review environment-variable references in the source and supply your own local values before starting it. Keep credentials out of Git; do not reuse committed credentials.

## Source entry points

- [index.js](index.js)
- [models/author.js](models/author.js)
- [models/book.js](models/book.js)
- [schema/schema.js](schema/schema.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
