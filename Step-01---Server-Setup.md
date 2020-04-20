## Content
* We check the [installation requirements](https://github.com/spmka/training#necessary-installations) 
* We setup the server project
* We install needed components
* We discuss npm semantic versioning
* We create a minimal running program to check our environment
* We use the integrated terminal in VSCode (set command prompt as the default shell)
* We discuss what Typescript is
* We discuss Exercise *Falsy-Truthy* from [Exercises](https://2sk10.csb.app)

## Setup the server project
### Create a new directory and initialize a NodeJS project:

    mkdir control-tower
    cd control-tower
    mkdir server
    cd server

### Initialize a new package.json file which holds all dependencies we need for the project

    npm init -f

### Install needed packages

We install TypeScript, ts-node-dev and @types/express as a development dependency and ExpressJS as a runtime dependency.
This command modifies the package.json file.

    npm install --save-dev typescript ts-node-dev @types/express
    npm install --save express

[[https://github.com/spmka/training/blob/master/doc/images/init-server.jpg]]

### Modify package.json
We open VSCode in the control-tower directory and make 3 changes to package.json in the server sub folder:
* replace *"main": "index.js"* with *"main": "server.ts"*
* delete the line under *"scripts"* that begins with *"test"*, we do not need it now
* add the following line under *"scripts"*:

    *"start": "tsnd --respawn server.ts"*

The package.json file looks now like this:

    {
      "name": "server",
      "version": "1.0.0",
      "description": "",
      "main": "server.ts",
      "scripts": {
        "start": "tsnd --respawn server.ts"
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

## Create the server and run it
### Create a new file called *server.ts* in the server directory.
And we add one line to the file and save it line:
* *console.log("Hello World!");*

### Start the server
* Open a terminal window in VSCode (Terminal -> New Terminal)
* Ensure that server is the current directory
* Type *npm start* and hit enter, the terminal should show a similar output like:


      tsnd --respawn server.ts
      Using ts-node version 8.6.2, typescript version 3.8.3
      Hello World!

### Check automatic restart of the server
* Change the contents of *server.ts* by adding a second exclamation mark after *World!*
* Save *server.ts* and the terminal should show something like:

      [INFO] 18:55:05 Restarting: control-tower/server/server.ts has been modified
      Using ts-node version 8.6.2, typescript version 3.8.3
      Hello World!!

The server was restartet because ts-node-dev recognized our change.
 
## Documentation Links
* https://docs.npmjs.com/about-semantic-versioning
* https://www.typescriptlang.org/
* https://github.com/whitecolor/ts-node-dev#ts-node-dev
* https://code.visualstudio.com/docs/editor/integrated-terminal
* https://code.visualstudio.com/docs/getstarted/keybindings
* https://2sk10.csb.app
* https://codesandbox.io
