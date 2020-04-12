## Content
* We create a VSCode debugging configuration for our server
* We create a VSCode debugging configuration for our client in Chrome
* We debug our Client directly in Chrome DevTools

## Debugging the Server from VSCode
* Add the parameter *--inspect* to the *npm start* script in *server/package.json*

      "scripts": {
        "start": "tsnd --inspect --respawn server.ts"
      }, 
* Click the Run (Debug) Button in the left toolbar of VSCode, and click "*create a launch.json file*"

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-server-1.jpg)
* Select *node* in the environment options

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-server-2.jpg)
* Modify the created file to the following content:

      {
        "version": "0.2.0",
        "configurations": [
          {
            "type": "node",
            "request": "attach",
            "name": "Attach to Server",
            "skipFiles": [
              "<node_internals>/**"
            ],
          }
        ]
      }
* Run *npm start* to start the server
* Add a breakpoint by clicking on the left side of the editor

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-server-3.jpg)
* Click the Run (Debug) Button in the left toolbar of VSCode
* Select the *"Attach to Server*" configuration
* Click the "*Start Debugging*" Button at the top

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-server-4.jpg)
* Do a request to the server to see the debugger stop at the breakpoint
* Use the debugging tools on the top to step through the code and inspect variables on the left

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-server-5.jpg) 
* Stop debugging by using the *Disconnect* button 

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-server-6.jpg)

## Debugging the Client from VSCode in Chrome
* Create a new launch configuration

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-client-1.jpg)

* Modify *launch.json* to the following content (the first configuration is the one for the client, the second for the server (see above)):

      {
        "version": "0.2.0",
        "configurations": [
          {
            "type": "chrome",
            "request": "launch",
            "name": "Launch Client",
            "url": "http://localhost:4200",
            "webRoot": "${workspaceFolder}/client"
          },
          {
            "type": "node",
            "request": "attach",
            "name": "Attach to Server",
            "skipFiles": [
              "<node_internals>/**"
            ],
          }
        ]
      }
* Create a breakpoint somewhere in the client code
* Start the client (server) by *npm start*
* Launch the client by running the debug configuration "*Launch Client*"

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-client-3.jpg)

* A new Chrome window appears running the client
* When the breakpoint is reached, you can step through the code and inspect variables

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-client-4.jpg)

* To stop debugging just close the Chrome window or hit the stop button

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-client-5.jpg)


## Debugging the Client directly in Chrome DevTools
* Open the Chrome Developer Tools by right click and inspect or type *Ctrl-Shift-c*

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-chrome-1.jpg)

* Select the *Sources* tab and hit *Ctrl-P* and type a part of the filename where you want to set a breakpoint

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-chrome-2.jpg)

* Set a breakpoint by clicking on the left side of the editor
* When the breakpoint is reached you can step through the code and inspect variables

    ![](https://github.com/spmka/training/blob/master/doc/images/debug-chrome-3.jpg)

## Documentation Links
* https://developers.google.com/web/tools/chrome-devtools
* https://developers.google.com/web/tools/chrome-devtools/shortcuts

