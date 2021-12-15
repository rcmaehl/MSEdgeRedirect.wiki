## Deploying with Batch Files
1. Put the `Setup.ini` file in the same directory as MSEdgeRedirect.exe

2. Run `msedgeredirect.exe /silentinstall`

3. `ERRORLEVEL` will report a code from the Return Values table

&nbsp;\
NOTE: Please be sure your are checking `ERRORLEVEL` not `%ERRORLEVEL%`.\
See https://devblogs.microsoft.com/oldnewthing/20080926-00/?p=20743

## Deploying with Powershell Scripts
1. Put the `Setup.ini` file in the same directory as MSEdgeRedirect.exe

2. Run `$exit=(Start-Process MSEdgeRedirect.exe -ArgumentList "/silentinstall" -PassThru -Wait).ExitCode`

3. `$exit` will report a code from the Return Values table

&nbsp;

## Return Values

Int|Name|Reason(s)
----|----|----
0|ERROR_SUCCESS|Install was successful
2|ERROR_FILE_NOT_FOUND|Setup.ini was not found
5|ERROR_ACCESS_DENIED|The program was ran without admin rights during: <br />* `Managed` set to `True`<br />* `Mode` set to `Service`<br />* An existing install was made with Admin Rights
87|ERROR_INVALID_PARAMETER|A passed command line flag was incorrect
160|ERROR_BAD_ARGUMENTS|The Setup.ini file had one or more invalid values
216|ERROR_EXE_MACHINE_TYPE_MISMATCH|You are running `MSEdgeRedirect_x86.exe` on a 64-bit machine
4315|ERROR_MEDIA_INCOMPATIBLE|Microsoft Edge is currently set as the default browser. The action was aborted to prevent infinite looping.


