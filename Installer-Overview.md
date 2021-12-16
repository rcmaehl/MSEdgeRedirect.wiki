![image](https://user-images.githubusercontent.com/716581/146102753-525b2f35-b883-4702-86a1-32308c014053.png)

## Mode

### * Active Mode

Active Mode is the best performing install choice. It requires admin rights for the install, and installs to the `%ProgramFiles%` folder. Active Mode uses [Image File Execution Options](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/xperf/image-file-execution-options) to replace selected Microsoft Edge Builds and acts _before_ Microsoft Edge would run.

### * Service Mode

Service Mode is the default install choice. It does not require admin rights, and only installs to your `%localappdata%` folder. Service Mode scans for new Microsoft Edge processes and acts only _after_ Microsoft Edge runs. In Service Mode, the application has a system tray icon.

![](https://i.imgur.com/D6JPqXA.png)

The system tray icon can be hidden by various means. Selecting `Hide MSEdge Redirect Icon from Tray` during the install will hide the icon by default. Additionally, choosing `Hide Icon` from the Tray Menu will hide it until the app is relaunched.

![](https://i.imgur.com/m0mYPQA.png)

----

## Options