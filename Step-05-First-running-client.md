## Content
* We discuss quokka.js (see also file quokka-test.ts)
* We create a new Angular project
* We cleanup the client directory
* We learn what an *Angular Component* is
* We setup an "empty" client an serve it

## Create a new Angular project
* cd into the *control-tower* folder
* Run the command *ng new client*

    -> Would you like to add Angular routing? **Yes**

    -> Which stylesheet format would you like to use? **SCSS**

[[https://github.com/spmka/training/blob/master/doc/images/init-client.jpg]]

## Cleanup client directory
* cd into the folder *control-tower/client*
* Delete the folder *client/e2e* we do not use this flavor of end to end tests
* Delete the folder *client/.git* we do not use git directly 
* Delete the files
    - client/.gitkeep
    - client/.gitignore
    - client/.editorconfig
    - client/karma.conf.js
    - client/tsconfig.spec.json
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
    
## Documentation Links
* https://angular.io/guide/architecture-components
* https://quokkajs.com/