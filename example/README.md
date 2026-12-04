## Example bot using Postgres for Bot Framework.

### Getting Started
You need to acces to a postgres server and the url/credentials. Postgres can also be ran locally.

> **Known issue: the sample bot does not currently run.** Its pinned dependencies have drifted apart. On Node 12 and Node 14 before 14.6, `restify` 11 fails at startup (`ReferenceError: FinalizationRegistry is not defined`). On Node 14.6 and later, the bot starts on port 5000 but every message to `/api/messages` returns HTTP 500, because the root package's `pg` 7.x client cannot connect on those Node versions and `restify` 11 rejects the sample's request handler. Fixing it needs dependency or code changes, so the steps below are kept for reference.

### Running localy (requires a Postgres server to be running)
* #### Build
  Please ensure that the root project is built by running the following commands at the root of this repo.

  Install Project Dependencies
  ``` npm install```

  Compile and build the TypeScript code
  ``` npm run build```

  Change directory to the example folder
  ``` cd example```

  Install Sample bot dependencies
  ``` npm install```

  Create a login role for your OS user and the database. `app.js` connects to `postgresql://localhost:5432/BotFramework` with no credentials, so it logs in as your OS user and needs the password from `PGPASSWORD`. Skip `createuser` if you already created the role for the tests in the root README:
  ```
  sudo -u postgres createuser --pwprompt "$USER"
  sudo -u postgres createdb -O "$USER" BotFramework
  ```

  Start the bot (it listens on port 5000, or on `PORT` if set)
  ```
  IFS= read -rs -p 'Postgres password: ' PGPASSWORD && export PGPASSWORD
  node app
  ```

### Running via Docker (will run a Postgres container)
(coming soon!)

### Interacting with the Bot via the Emulator
* Install the [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator)
*  Once installed, run the program and navigate to
  ``` File --> Open Bot Configuration```
  Select the bot file in this project.
* Enter any text and notice the counter increments on the repsonse.
* ![](readme_assets/sample_conversation.png)



* Open postgres and execute the following commands.

  * ``` sudo su - postgres ```

  * ``` psql -d BotFramework```

  * ``` \d states ```

  * ```sql SELECT * FROM state; ```

  * You should see two entries one for conversation state another for user state.

  * ![](readme_assets/psql.png)

#### Documentation
* [BotBuilder State](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-concept-state?view=azure-bot-service-4.0)

* [Using the Emulator](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-debug-emulator?view=azure-bot-service-4.0)

