
Power Commands for Visual Studio
	Link - https://marketplace.visualstudio.com/items?itemName=VisualStudioProductTeam.
Productivity Power Tools 2017
	Link - https://marketplace.visualstudio.com/items?itemName=VisualStudioProductTeam.ProductivityPowerPack2017
Web Essentials 2017
	Link - https://marketplace.visualstudio.com/items?itemName=MadsKristensen.WebExtensionPack2017

Usefull Tool
	http://cmder.net/

In cmder setting goto Tasks
a. CMD
	1.  /icon "%CMDER_ROOT%\icons\cmder_red.ico"
	2. *cmd /k "%ConEmuDir%\..\init.bat" -new_console:t:"CMD Admin"
	3. Shortcut key ctrl+alt+c

b. Visual Studio Developer Command
	1.  /icon "%CMDER_ROOT%\icons\cmder_blue.ico"
	2. *cmd.exe /k ""%ConEmuDir%\..\init.bat" & "C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\Common7\Tools\VsDevCmd.bat"" -new_console:t:"DevCMD Admin"
	3. Shortcut key ctrl+alt+v

d. Powershell
	1.   /icon "%CMDER_ROOT%\icons\cmder_blue.ico"
	2. *PowerShell -ExecutionPolicy Bypass -NoLogo -NoProfile -NoExit -Command "Invoke-Expression '. ''%ConEmuDir%\..\profile.ps1'''"  -new_console:t:"PS Admin" 
	3. Shortcut key ctrl+alt+p
		
e. BASH
	1.   /icon "%CMDER_ROOT%\icons\cmder_purple.ico"
	2. *cmd /c "%ConEmuDir%\..\git-for-windows\bin\bash --login -i"  -new_console:d:t:"Bash Admin"
	3. Shortcut key ctrl+alt+b