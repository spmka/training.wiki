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