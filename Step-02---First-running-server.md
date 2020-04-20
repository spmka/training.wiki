## Content
* We define some settings for VSCode
* We use the integrated terminal in VSCode (set command prompt as the default shell)
* We create a running server with some endpoints
* We test the endpoints with the VSCode Plugin "*Rest-Client*"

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

## Documentation Links
* https://code.visualstudio.com/docs/editor/integrated-terminal
* https://code.visualstudio.com/docs/getstarted/keybindings