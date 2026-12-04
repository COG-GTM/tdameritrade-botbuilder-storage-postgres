[![Github All Releases](https://img.shields.io/github/downloads/TDAmeritrade/botbuilder-storage-postgres/total.svg)][![FOSSA Status](https://app.fossa.io/api/projects/git%2Bgithub.com%2FTDAmeritrade%2Fbotbuilder-storage-postgres.svg?type=shield)](https://app.fossa.io/projects/git%2Bgithub.com%2FTDAmeritrade%2Fbotbuilder-storage-postgres?ref=badge_shield)
() [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![Twitter](https://img.shields.io/twitter/url/https/github.com/TDAmeritrade/botbuilder-storage-postgres.svg?style=social)](https://twitter.com/intent/tweet?text=Wow:&url=https%3A%2F%2Fgithub.com%2FTDAmeritrade%2Fbotbuilder-storage-postgres) [![FOSSA Status](https://app.fossa.io/api/projects/git%2Bgithub.com%2FTDAmeritrade%2Fbotbuilder-storage-postgres.svg?type=large)](https://app.fossa.io/projects/git%2Bgithub.com%2FTDAmeritrade%2Fbotbuilder-storage-postgres?ref=badge_large)

# State Storage for Bot Framework using Postgres

This project provides a Postgres storage mechanism for [Bot Framework-JS SDK V4](https://github.com/Microsoft/botbuilder-js).

It allows you to store bot state in Postgres, so that you can scale out your bot, and be more resilient to bot server failures.

For more information about the botbuilder community, please visit [the botbuilder community project](https://github.com/BotBuilderCommunity/botbuilder-community-js).

## Requirements

-   [NodeJS](https://nodejs.org/en/) 12.22.x (the latest 12.x release) to install dependencies, build and run tests. Earlier 12.x releases fail with `Error: Not supported` when mocha loads. Node 10 cannot load some of the current transitive dependencies, and on Node 14 and later the pinned `pg` 7.x client never connects, so requests and tests time out.
-   A Postgres server and a role that can log in to it with a password (see [Local development](#local-development)).

## Installation

```bash
npm install botbuilder-storage-postgres
```

## Sample Usage

```JavaScript
const postgresStorage = new PostgresStorage({
  uri : process.env.POSTGRES_URI
});

const conversationState = new ConversationState(postgresStorage);
```

Where `POSTGRES_URI` is set in `.env` or your secrets store of choice according to LibPQ Connection String standards. E.g.

`postgresql://[user[:password]@][netloc][:port][,...][/dbname][?param1=value1&...]`

Include the user and password in the URI (or leave them out and set the standard `PGUSER` / `PGPASSWORD` environment variables): a URI with no credentials connects as your OS user with no password, which most Postgres installs reject.

**NOTE** Make sure to encode special characters in the password. More details on [percent encoding](https://en.wikipedia.org/wiki/Percent-encoding#Reserved_characters)

### Methods

The `conversationState` declared above would have three methods attached: 
* [read](https://github.com/TDAmeritrade/botbuilder-storage-postgres/blob/99e3cb39e27abf18c2e187ee572652a80e99862d/src/PostgresStorage.ts#L102). Signature: `async read(stateKeys: string[]): Promise<StoreItems>`
* [write](https://github.com/TDAmeritrade/botbuilder-storage-postgres/blob/99e3cb39e27abf18c2e187ee572652a80e99862d/src/PostgresStorage.ts#L117). Signature: `async write(changes: StoreItems): Promise<void>`
* [delete](https://github.com/TDAmeritrade/botbuilder-storage-postgres/blob/99e3cb39e27abf18c2e187ee572652a80e99862d/src/PostgresStorage.ts#L156). Signature: `async delete(keys: string[]): Promise<void>`

For information about the types expected and returned with each method, please check out the source and read the [Microsoft Storage Interface](https://docs.microsoft.com/en-us/javascript/api/botbuilder-core/storage?view=botbuilder-ts-latest) documentation. 

## Local development

Run these from the root of a clone of this repo, with Node 12.22.x active and a local Postgres server running.

1. Install dependencies and build:

    ```bash
    npm install
    npm run build
    ```

    `npm run build` prints TypeScript errors from `node_modules/sequelize/types` and exits with code 2, because TypeScript 3.6 cannot parse the current Sequelize type definitions. It still writes `lib/PostgresStorage.js`, which is all the tests and the example need. Because `npm run test:unit` and `npm run test:integration` start with `npm run build &&`, they stop at that error, so run the test commands below directly.

1. Create a Postgres role for your OS user and the test database. Both the unit and the integration tests connect to `postgresql://localhost:5432/botbuilderPostgresTestDb`. `createuser` prompts for a password; choose your own:

    ```bash
    sudo -u postgres createuser --pwprompt "$USER"
    sudo -u postgres createdb -O "$USER" botbuilderPostgresTestDb
    ```

1. Run the unit and integration tests, passing the password through `PGPASSWORD` since the test URI has no credentials (`read` prompts for it so it stays out of your shell history):

    ```bash
    IFS= read -rs -p 'Postgres password: ' PGPASSWORD && export PGPASSWORD
    npx nyc mocha test/unit
    npx nyc mocha test/integration
    ```

## Configuration Options

| Field        | Description                                                    | Value      |
| ------------ | -------------------------------------------------------------- | ---------- |
| `uri`        | The Postgres connection URI                                    | _Required_ |
| `collection` | The name you'd like given to the table the bot will reference. | _Optional_ |
| `logging`    | Whether or not you want logging of transactions enabled.       | _Optional_ |

> &#X26A0; Caution: you **should not store postgres URI in code!** Get the `uri` from a configuration such as environment variable or a secrets store in your environment. It may contain sensitive password in the clear and should **never be stored in code**!

See [Postgres Connection URI format](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING) in the official documentation to learn more about the connection `uri` parameter value.

---

\*

-   botbuilder-storage-postgres
-   Copyright 2019 TD Ameritrade. Released under the terms of the MIT license.
-   ***
