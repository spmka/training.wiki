## Content
* We define some settings for VSCode
* We create a running server with some endpoints
* We test the endpoints with the VSCode Plugin *Rest-Client*.

## Settings in VSCode

Open the settings dialog in VSCode -> File -> Preferences -> Settings.
Select the *Worksapce* settings.
Change any value, VSCode should create a folder *.vscode* with a file *settings.json*.

Open this file and replace the content with the lines below and save the file.

    {
      "javascript.format.insertSpaceAfterOpeningAndBeforeClosingNonemptyBraces": false,
      "typescript.format.insertSpaceAfterOpeningAndBeforeClosingNonemptyBraces": false,
      "editor.useTabStops": false,
      "editor.tabSize": 2,
      "editor.detectIndentation": false,
      "typescript.preferences.quoteStyle": "single",
      "javascript.preferences.quoteStyle": "single"
    }
## Creating a running server with some endpoints
Refer to the training sessions and the files in step02.

## Installation of the *Rest-Client* Plugin
Click the plugins button on the left of VSCode and type *rest client* in the search field on the top.

![](https://github.com/spmka/training/blob/master/doc/images/Plugins.jpg)

Select REST Client and click the green install button.

![](https://github.com/spmka/training/blob/master/doc/images/REST%20Client%20Plugin.jpg)