## Content
* First we install chance.js
* We use chance.js to create a lot of log entries test data
* We use chance.js to create a lot of hardware usages test data

## Installation of chance.js
* Open a terminal in VSCode and cd into the server directory
* Run the command *npm install chance --save* to install chance.js
* Run the command *npm install @types/chance --save-dev* to install the typescript types for chance.js

After the installation we have on new dependency, a new devDependency and the *package.json* file looks like this:

    {
      "name": "server",
      "version": "1.0.0",
      "description": "",
      "main": "server.",
      "scripts": {
        "start": "tsnd --respawn server.ts"
      },
      "keywords": [],
      "author": "",
      "license": "ISC",
      "devDependencies": {
        "@types/chance": "^1.0.9",
        "@types/express": "^4.17.3",
        "ts-node-dev": "^1.0.0-pre.44",
        "typescript": "^3.8.3"
      },
      "dependencies": {
        "chance": "^1.1.4",
        "express": "^4.17.1"
      }
    }

## Documentation Links
* https://chancejs.com