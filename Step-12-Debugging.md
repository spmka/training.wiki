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


## Debugging the Client directly in Chrome DevTools

