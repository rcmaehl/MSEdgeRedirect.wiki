## License Page

![](https://i.imgur.com/90G9E0K.png)

The license page contains a brief summary of the [GNU Lesser General Public License v3](https://en.wikipedia.org/wiki/GNU_Lesser_General_Public_License), this is generally referred to as a [copyleft license](https://en.wikipedia.org/wiki/Copyleft). Additionally, a [TL;DR](https://www.merriam-webster.com/dictionary/TL%3BDR) summary of the license is prepended at the top.

This license **MUST** be agreed to during an install or upgrade.

----

## Mode Page

![](https://i.imgur.com/Irb9oTG.png)

### Active Mode

  * Active Mode is the best performing install choice. It requires admin rights for the install, and installs to the `%ProgramFiles%` folder. Active Mode uses [Image File Execution Options](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/xperf/image-file-execution-options) to replace selected Microsoft Edge Builds and acts _before_ Microsoft Edge would run.

### Service Mode

  * Service Mode is the default install choice. It does not require admin rights, and only installs to your `%localappdata%` folder. Service Mode scans for new Microsoft Edge processes and acts only _after_ Microsoft Edge runs. In Service Mode, the application has a system tray icon.\
&nbsp;\
![](https://i.imgur.com/D6JPqXA.png)

	The system tray icon can be hidden by various means. Selecting `Hide MSEdge Redirect Icon from Tray` during the install will hide the icon by default. Additionally, choosing `Hide Icon` from the Tray Menu will hide it until the app is relaunched.\
&nbsp;\
![](https://i.imgur.com/m0mYPQA.png)

### Window Reader Mode (Coming Soon)

  * Placeholder Description

### Edge Extension Mode (Coming Soon)

  * Placeholder Description

----

## Settings Page

![](https://i.imgur.com/ZMZkdkb.png)

### Active Mode Options

  * This option allows you to limit which Microsoft Edge Builds are affected by Active Mode. Edge Stable, Beta, Dev, and Canary are available to be selected. 

### Service Mode Options

#### Hide Service Mode from Tray

  * This option hides the icon from the system tray.

#### Start Service Mode with Windows

  * This option adds a shortcut to MSEdgeRedirect in the user startup folder to have the application start with Windows.

### De-embed Windows Store 'Apps'

  * This option converts web apps from the Windows Store to their actual web pages in the browser. Any app that states "This app requires the latest version of Microsoft Edge" is a web app and will be de-embedded if this option is selected. An example of this is the [Wikipedia app](https://www.microsoft.com/en-us/p/wikipedia/9wzdncrfhwm4?activetab=pivot:overviewtab). 

### Redirect PDFs to

  * This option redirects PDFs to a seperate application if selected. This will not affect the default PDF handler, only PDFs that attempt to open in Microsoft Edge.

### Replace Bing Search Results with

  * This option swaps Bing.com, which is the default Windows Search Engine, to one of your choosing. Options include Ask, Baidu, Custom, DuckDuckGo, Ecosia, Google, Sogou, Yahoo, and Yandex. The default, if chosen, is Google.

### Replace Weather Results with

  * This option swaps MSN.com, which is the default Windows Weather Provider, to one of your choosing.  Options include AccuWeather, DarkSky, Weather.com, Weather.gov, Windy, WUnderground, Ventusky, and Yandex The default, if chosen, is Weather.com.

----

## Finish Page

![](https://i.imgur.com/4mB4Rz4.png)

### Launch Service Mode Now

  * If Service Mode was selected in the Mode Page, this option will launch MSEdge Redirect. This option is checked by default.

### Create Start Menu Shortcuts

  * This option will create shortcuts based on the mode selected on the Mode Page. If Active Mode, this option will create a shortcut to configure Settings. If Service Mode, this option will create a shortcut to launch MSEdge Redirect and a shortcut to configure settings. This option is checked by default.

### Donate to the Project via Paypal

  * This option will open the PayPal.Me page for Robert Maehl. Donations are always appreciated. This option is NOT checked by default.