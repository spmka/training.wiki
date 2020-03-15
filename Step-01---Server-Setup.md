Create a new directory and initialize a NodeJS project:

    mkdir control-tower
    cd control-tower
    mkdir server
    cd server

Initialize a new package.json file which holds all dependencies we need for the project

    npm init -f

Install TypeScript as a development dependency and ExpressJS as a runtime dependency. This command modify the package.json file.

    npm install --save-dev typescript ts-node-dev @types/express
    npm install --save express

[[https://github.com/spmka/training/blob/master/doc/images/init-server.jpg]]

The package.json file looks now like this:

    {
      "name": "server",
      "version": "1.0.0",
      "description": "",
      "main": "index.js",
      "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1"
      },
      "keywords": [],
      "author": "",
      "license": "ISC",
      "devDependencies": {
        "@types/express": "^4.17.3",
        "ts-node-dev": "^1.0.0-pre.44",
        "typescript": "^3.8.3"
      },
      "dependencies": {
        "express": "^4.17.1"
      }
    }



Documentation links:
* https://www.typescriptlang.org/
* https://expressjs.com/de/