# Locations And Priority

## By Default
Settings Values will attempt to be read from the following locations in the following order:

* `HKLM\SOFTWARE\Policies\Robert Maehl Software\MSEdgeRedirect`
* `HKLM\SOFTWARE\Robert Maehl Software\MSEdgeRedirect`
* `HKCU\SOFTWARE\Robert Maehl Software\MSEdgeRedirect`
* `%LocalAppData%\MSEdgeRedirect\Settings.ini`
* `.\Settings.ini`

## In Portable Mode
Settings Values will attempt to be read from the following locations in the following order:

* `HKLM\SOFTWARE\Policies\Robert Maehl Software\MSEdgeRedirect`
* `.\Settings.ini`

# Values and Value Types

## When Using Registry

Key|Type|Accepted Values
----|----|----
NoApps|REG_DWORD|`0` or `1`
NoBing|REG_DWORD|`0` or `1`
NoPDFs|REG_DWORD|`0` or `1`
NoTray|REG_DWORD|`0` or `1`
NoUpdates|REG_DWORD|`0` or `1`
PDFApp|REG_SZ|`<a valid file path>`
Search|REG_SZ|`Ask`, `Baidu`, `Custom`, `DuckDuckGo`, `Ecosia`, `Google`, `Sogou`, `Yahoo`, OR `Yandex`
SearchPath|REG_SZ|`<a valid URL>`

## When Using .ini File

\<Coming Soon\>