# ModOrganizer2-in-Linux-with-Steam
A tutorial on how to set up ModOrganizer2 for Steam Games in Linux


||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
Missing:
||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
STEAM_COMPAT_CLIENT_INSTALL_PATH=/usr/bin/steam STEAM_COMPAT_DATA_PATH=/mnt/Data/Spiele/PC/Steam/steamapps/compatdata/489830/ /home/Hannes/.local/share/Steam/compatibilitytools.d/GE-Proton9-25/proton run /home/Hannes/Schreibtisch/Spiele/Steam/steamapps/compatdata/489830/pfx/drive_c/Modding/
WINEPREFIX=/mnt/Data/Spiele/PC/Steam/steamapps/compatdata/489830/pfx/ winetricks
||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||	
Präambel
	
	Modding in Proton
	Hannes, Februar 2025

	Contents:
		Präambel               -	General Information
		First Steps            -	Preparations for installing MO2
		Important Commands     -	The Commands you need to run .exes in - and modify - the proton wine prefix
		Mod Organizer 2        -	Set up MO2 for a Steam Proton Game (only works for proton, native linux games don't work because MO2 needs an .exe to manage)
		ReShade                -	Set up ReShade for your Proton Instance
		Skyrim-specific Stuff  -	Set up Skyrim Specific Mod Tools like SKSE and BethINI
		OpenMW-specific Stuff  -	Set up MO2 for a native Linux OpenMW install (also works on Windows)


	Important Note:
		When I say "install" while talking about an .exe it is always implied, that you run the .exe inside of the wine prefix of the game you are trying to do stuff with.
		Every Proton Game has it's own prefix in the "compatdata" folder, so everything you install is allwas for one specific game. 
		If you want to install e.g. MO2 for multiple Games, you have to do it seperately for every game and also run the respective MO2.exe to run MO2.
		Also when you see C:/ in a path, that's the "/pfx/drive_c" folder in the proton prefix 
		I highly recommend to create a folder named "Modding" in the "drive_c" directory (C: Drive) and install everything in there.
		I also recommend to use the "Portable Install" option when installing MO2, because then everything will be in the MO2 Folder instead of somewhere in the Windows Filesystem
		You can also download the MO2 Archive from GitHub instead of the Installer and just extract the MO2 Folder into the Modding Folder. It`s the same as a portable Install.
		

	Problems:
 -	You need to start up steam before you press start in MO2. Otherwise MO2 will start up steam and then steam will start the game in a broken state.
		Nothing happens then and when you stop the game in steam, steam will crash and restart itself and the game. And then you are stuck in this loop
		until you manage to kill steam or just log out of your desktop session and log  back in again.
 -	LOOT Order doesn't get applied in MO2



	Thanks to:
			"Intelligent Gaming" on YouTube for the impeccable MO2 Setup Tutorial
			Some deleted guy on Reddit for the ReShade Setup
			"gings7" on Reddit for the Font Smoothing
			"GamerPoets" on YouTube for all the tutorials
			Valve for being unable to suck


	Examples from my Laptop for some things explained below:

		Commands to run .exes and use winetricks:
		
			STEAM_COMPAT_CLIENT_INSTALL_PATH=/usr/bin/steam STEAM_COMPAT_DATA_PATH=/mnt/Data/Spiele/PC/Steam/steamapps/compatdata/489830/ /home/Hannes/.local/share/Steam/compatibilitytools.d/GE-Proton9-25/proton run /home/Hannes/Schreibtisch/Spiele/Steam/steamapps/compatdata/489830/pfx/drive_c/Modding/ModOrganizer.exe
			WINEPREFIX=/mnt/Data/Spiele/PC/Steam/steamapps/compatdata/489830/pfx/ winetricks


	Shortcut to Start Modded Game through MO2 without having to open it:
		
			Environment Variables:  STEAM_COMPAT_CLIENT_INSTALL_PATH=/usr/bin/steam STEAM_COMPAT_DATA_PATH=/mnt/Data/Spiele/PC/Steam/steamapps/compatdata/489830/
			Programm:               /home/Hannes/.local/share/Steam/compatibilitytools.d/GE-Proton9-25/proton
			Arguments:              run /mnt/Data/Spiele/PC/Steam/steamapps/compatdata/489830/pfx/drive_c/Modding/MO2/ModOrganizer.exe moshortcut://:SKSE
			Working Directory:      /mnt/Data/Spiele/PC/Steam/steamapps/compatdata/489830/pfx/drive_c/Modding/MO2/


||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
First Steps
	
	Install Steam (the Linux Client)
	Open Steam and Install the Game
	Go to Game Settings -> Compatibility and set Proton Version
	Start Game until Gameplay to populate the Folders

	Download the latest Visual C++ Redistributable Installer
	(.NET Framework is already installed via wine)

	Find and copy those four Directories for later use:

		<steam executable>
		$	whereis steam

		<game directory>
			check in the steam settings where steam is installing the games
			<Steam Directory>/steamapps/common/<your game>

		<proton path>
			check which proton version is set in the compatibility tab in the steam settings of the respective game
			~/.local/share/Steam/compatibilitytools.d/<folder of your proton version>/proton

		<game prefix>
			find game ID in steam -> game settings -> Updates -> It's written on the bottom of the panel
			<Steam Direcotry>/steamapps/compatdata/<Game ID>

||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
Important Commands

	General Command to run installers and programs inside the proton prefix:
		STEAM_COMPAT_CLIENT_INSTALL_PATH=<steam executable> STEAM_COMPAT_DATA_PATH=<game prefix> <proton path> run <path to .exe>

	Winetricks for the proton prefix:
		WINEPREFIX=<game prefix>/pfx winetricks

||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
Mod Organizer 2 

	Install  Visual C++ Redistributable and then Mod Organizer 2 as a portable installation inside of the game wine prefix.
	I highly recommend installing it to C:/Modding inside of the wine prefix and to do everything else in there too, so you can always use the same path

	Run Mod Organizer, link Nexus Account and enter Steam log-in Data in the Settings.

	Create a Desktop Shortcut by generating a new Starter (KDE) or just copying an existing one on your desktop.
	Make it run the full command to start MO2. The Program used is wine.


	Set up nxmhandler to use MO2 for downloading from nexusmods via nxm links:
		touch <path to MO2 folder>/nxmhandlerSkyrim
			>	#!/bin/bash
			>	STEAM_COMPAT_CLIENT_INSTALL_PATH=<steam executable> STEAM_COMPAT_DATA_PATH=<game prefix> <proton path> run <MO2 folder>/nxmhandler.exe "$1"

		sudo mv <path to MO2 folder>/nxmhandlerSkyrim /usr/local/bin/
		sudo chmod +x /usr/local/bin/nxmhandlerSkyrim


		Firefox:
			about:config
			enter "network.protocol-handler.expose.nxm"
			--> create and set to false
			--> download .nxm link and choose nxmhandlerSkyrim as default 


	General maintenance Stuff and Fonts:
		$	WINEPREFIX=<proton game prefix path> winetricks
				Settings: 		Enable Fonts Smoothing RGB
				Install Fonts:	arial, lucida, tahoma
				install DLLs:	d3dcompiler_47.dll, dxgi.dll (need to be in the same folder as SkyrimSE.exe for SKSE and ReShade, skip if they are already there)
				winecfg:		Libraries -> Add both DLLs (d3dcompiler "native", dxgi "native, built")

	Create Desktop Shortcut:
		You can create a new one (recommended) or just copy an existing one from your desktop and change it. Then enter the following Parameters
		MO2 Starter:
			Environment Variables:	STEAM_COMPAT_CLIENT_INSTALL_PATH=<steam executable> STEAM_COMPAT_DATA_PATH=<game prefix>
			Programm:				<proton path>
			Arguments:				run <path to ModOrganizer.exe>
			Working Directory:		<path to 'MO2' folder>

		Start Game through a MO2 Menu Entry:
			Add "moshortcut://:<MO2 Menu Entry>" at the end of the Arguments Line , seperated by a space character
||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
LOOT

	Download LOOT installer
	Create a folder for LOOT in your "Modding" folder
	Run the installer and install LOOT into the folder you just created (keep the ckeckbox that says to download .yaml masterlists checked)
	Open MO2 and add LOOT as an executable
	Run LOOT through MO2
	In LOOT, go to "Settings"
	
	For the Masterlist Update to work, you need to copy the URL in "Settings->General->Masterlist Prelude Source" into "Settings-> <your game> -> Masterlist Source.
	Masterlist Source:	 https://raw.githubusercontent.com/loot/prelude/v0.26/prelude.yaml
	
	Click "Update Masterlist"
	Sort your Mods
	Save the new load order
	Close LOOT. The new load order will be applied after LOOT has been quit.
	
||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
ReShade
		
	Download and Install ReShade with full AddOn Support in the wine prefix of the game you want to install it for.
	Copy d3dcompiler_47.dll and dxgi.dll into <game directory> via winetricks or copying from the MO2 Folder, if not already present.
	If it fails starting, try removing (or renaming) d3dcompiler_47.dll
	Winecfg --> Libraries  --> Add both DLLs. Set d3dcompiler to "native" and dxgi to "native, built".
	
||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
Skyrim-specific Stuff

	Install SKSE:
		Download SKSE64 and Extract next to MO2 Folder
		Follow SKSE Install instructions (run installer and move files)
		Open Mod Organizer, add SKSE64.exe and always start game through this entry

	Run Beth INI:
		Optional: Make a Backup of Skyrim.ini and SkyrimPrefs.ini inside of <game prefix>\drive_c\users\steamuser/My Documents/My Games/Skyrim/
		Download BethINI Standalone Version(BethINI Pie doesn't work) and extract next to MO2 Folder
		$	cd <path to bethINI standalone exe> 
		$	STEAM_COMPAT_CLIENT_INSTALL_PATH=<steam executable> STEAM_COMPAT_DATA_PATH=<game prefix> <proton path> run <path to bethINI standalone exe>

	SSE Engine Fixes:
		Install Part 1 through MO2
		Download Part 2 and extract the DLLs into  <game directory>

	Community Shaders:
		CS needs d3dcompiler_47.dll in thesame directory as Skyrim.exe. Otherwise the Game won't start. It's somewhere in the MO2 Folder, search for it and copy. Or install it via winetricks
		Install from nexusmods including dependencies and shaders
		(Move Shader Cache from /MO2/overwrite to /MO2/mods/Community Shaders)
		Just get the base plugin and all other Modules (you can see which you are missing if you open the CS menu in-game by pressign DELETE. The missing modules will be greyed out.

	Weather:
		Install NAT.ENB III and NAT.CS and put them at the very end of your load order. (LOOT puts them elsewhere, I don't know which is better)
		Sortet by priority NAT.ENB first and NAT.CS second.

	DLAA:
		DLAA is integrated in Community Shaders already. Display Settings -> Anti Aliasing
		No need to turn off TAA with BethINI because CS uses only one type of AA at a time
		
	DLSS, FSR2, XeSS (Upscaling):
		Might be obsolete since it has been integrated into Community Shaders also.
		Install "UpscalerBasePlugin" (follow the instructions!)
		Install "Skyrim Upscaler - DLSS FSR2 XeSS"
		Enjoy!
		

||------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------||
OpenMW specific Stuff

	Coming Soon!
	Ideas:
			Create  a fake "Morrowind.exe" for MO2 to Manage. Since you don't start OpenMW through MO2 anyways, it doesn't matter.
			This makes it so the "Data Files" Folder Managed by MO2 is the same as the one used by OpenMW

		
