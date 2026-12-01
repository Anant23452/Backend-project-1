# Express and EJS Starter

A small Node.js backend exercise that configures Express, body parsing, a static-files path, and an EJS-rendered home route.

## Source

- [app.js](app.js): server setup and `GET /`.
- [views](views): EJS templates.
- [package.json](package.json): Express, EJS, and Morgan dependencies.

## Run locally

~~~sh
git clone https://github.com/Anant23452/Backend-project-1.git
cd Backend-project-1
npm ci
node app.js
~~~

Open http://localhost:3000. Use a current Node.js LTS runtime. The package's legacy `main` field says index.js, but the checked server entry is app.js.

## Scope

This repository is a backend starter/learning exercise. It does not implement a database, login/session flow, or a complete CRUD application. The configured public directory is not present in the checked tree.

The npm test command is still the default placeholder. Next steps are to choose one small resource, add validation and error handling, and test its request flow. Preserve the existing ISC package-license metadata.
