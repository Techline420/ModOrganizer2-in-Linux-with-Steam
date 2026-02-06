# ModOrganizer2 on Linux for Steam
A step-by-step tutorial on how to set up ModOrganizer2 for Steam Games in Linux   
  
   Explains how to:
  
  *  Install MO2 in Linux (the correct way imo)  
  *  Set it up so it works flawlessly and start it with a regular desktop starter  
  *  Install and set up LOOT  
  *  Use ReShade  
  *  Set up Skyrim-specific stuff like BethINI, SKSE, SSE Engine Fixes and Community Shaders  
      
  After this you will hopefully understand how the whole thing works and make tweaks yourself.  
  It is actually VERY straightforward even if the long commands don't look like it.  
  This is thanks to Valve's ingenious design of Proton btw.  

---------------------------------------------------------------------------------------------------------------------------------------------------------  
 
Thanks to:
      
  * "Intelligent Gaming" on YouTube for the impeccable MO2 Setup Tutorial  
  * Some deleted guy on Reddit for the ReShade Setup  
  * "gings7" on Reddit for the Font Smoothing  
  * "GamerPoets" on YouTube for all the tutorials  
  * Valve for being unable to suck  

---------------------------------------------------------------------------------------------------------------------------------------------------------  
 
Important Notes:
      
  * When I say "install" while talking about an .exe it is always implied, that you run the .exe inside of the wine prefix of the game you are trying to do stuff with.  
    Every Proton Game has it's own prefix in the "compatdata" folder, so everything you install is allwas for one specific game.  
  * If you want to install e.g. MO2 for multiple Games, you have to do it seperately for every game and also run the respective MO2.exe to run MO2.  
    Also when you see C:/ in a path, that's the "/pfx/drive_c" folder in the proton prefix	
  * I highly recommend to create a folder named "Modding" in the "drive_c" directory (C: Drive of the prefix) and install everything in there.
    I also recommend to use the "Portable Install" option when installing MO2, because then everything will be in the MO2 Folder instead of somewhere in the Windows Filesystem
    You can also download the MO2 Archive from GitHub instead of the Installer and just extract the MO2 Folder into the Modding Folder. It`s the same as a portable Install.
  * When using paths that contain a space character, always put the path in quotes ("<path with spaces>")
  * Be aware of which slash you are using. Since you are using Windows Programs, sometimes the reason something won't work is just that the path is
    either a Windows path when it should be a Linux path or the other way around. Also always use absolute paths to avoid annoyances.	
  * You need to start up steam before you press start in MO2. Otherwise MO2 will start up steam and then steam will start the game in a broken state.
    Nothing happens then and when you stop the game in steam, steam will crash and restart itself and the game. And then you are stuck in this loop
    until you manage to kill steam or just log out of your desktop session and log  back in again.
  * I highly reccomend to make a textfile to paste all your paths and commands into, because you will need them more than once  


---------------------------------------------------------------------------------------------------------------------------------------------------------  
    
