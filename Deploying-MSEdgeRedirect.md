1. Create, or Put, the `Setup.ini` file in the same directory as MSEdgeRedirect.exe

2. Run `msedgeredirect.exe /silentinstall`

3. `ERRORLEVEL` will report a code from the Return Values table

&nbsp;\
NOTE: Please be sure your are checking `ERRORLEVEL` not `%ERRORLEVEL%`.\
See https://devblogs.microsoft.com/oldnewthing/20080926-00/?p=20743

## Return Values

Int|Name|Reason
----|----|----
0|ERROR_SUCCESS|Install was successful
2|ERROR_FILE_NOT_FOUND|Setup.ini was not found
5|ERROR_ACCESS_DENIED|`Managed` was set to `True`, or `Mode` was set to `Service`, without Admin Rights.
160|ERROR_BAD_ARGUMENTS|The Setup.ini file had one, or more, invalid values


