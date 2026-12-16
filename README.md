# Music catalog API

A Spotify-inspired backend for managing songs, artists and personal playlists. I built this learning project to practise REST API design with **TypeScript, NestJS, Prisma and PostgreSQL**. The project covers catalog data and user accounts. Audio streaming is outside its scope.

[Data model](./prisma/schema.prisma) · [Songs](./src/songs/songs.controller.ts) · [Playlists](./src/playlists/playlists.controller.ts) · [Authentication](./src/auth/auth.controller.ts)

## What the API does

| Area | Routes | Purpose |
| --- | --- | --- |
| Songs | `GET /songs` and `GET /songs/:id` | Browse the catalog and look up a track. |
| Catalog management | `POST /songs`, `PUT /songs/:id` and `DELETE /songs/:id` | Add a song, edit its metadata or remove it. |
| Playlists | `POST /playlists` | Create a playlist that belongs to a user. |
| Accounts | `POST /auth/signup`, `POST /auth/login` and `GET /auth/profile` | Register, sign in and retrieve a profile. |

## How the data fits together

A user can own multiple playlists. A playlist can include many songs, and a song can appear in more than one playlist. A second many-to-many relation lets multiple artists share credit for a song. Prisma maps both relationships to PostgreSQL.

The [application module](./src/app.module.ts) groups the catalog, playlists, users and authentication into separate NestJS modules. The [entry point](./src/main.ts) enables request validation. Swagger is configured at `/api` only when the production configuration is selected.

## Local development

Use Node.js, npm and an isolated PostgreSQL database with disposable test data. Keep development credentials out of version control and use a clean shell without production secrets.

1. Run `npm ci` from the repository root.
2. Create a local `.env.development` file using the [configuration validator](./src/users/config/env.validation.ts) as a reference. Set `NODE_ENV=development`, a numeric `PORT` and a test-only `SECRET`. Configure `DATABASE_URL`, `DB_HOST`, `USERNAME`, `PASSWORD` and `DB_NAME` for the same database.
3. Generate the Prisma client, apply the development migrations and start the API.

~~~bash
npm run generate
npm run migrate:dev
npm run start:dev
~~~

Use the configured port to try `GET /songs`. The database starts without sample songs unless you add them.

## Project commands

| Command | Purpose |
| --- | --- |
| `npm run build` | Compile the NestJS application. |
| `npm test` | Run the Jest unit test suite. |
| `npm run test:e2e` | Run the end-to-end test configuration. |

See [package.json](./package.json) for the full list of scripts. The project started from the [NestJS starter](https://github.com/nestjs/typescript-starter).
