## Content
* We cleanup the client directory
* We setup an "empty" client an serve it

## Cleanup client directory
* Delete the folder *client/e2e* we do not use this flavor of end to end tests
* Delete the folder *client/.git* we do not use git directly 
* Delete the files
    - client/.gitkeep
    - client/.gitignore
    - client/.editorconfig
    - client/karma.conf.js
    - client/src/test.ts
    - client/src/app/app.component.spec.ts

## Modify client and start it
* Open file *client/src/app/app.component.html* and replace the whole content with:

    `<h1>Control Tower</h1>`
* Open a VSCode terminal and cd into the directory client
* Run the command *npm start*
    The client compiles which can last some minutes for the first compile
    The output should look like:

    ![](https://github.com/spmka/training/blob/master/doc/images/first-compile.jpg)  
* Now we can open the client at hhttp://localhost:4200 and we should see:

    ![](https://github.com/spmka/training/blob/master/doc/images/first-run.jpg)
    