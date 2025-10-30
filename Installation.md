## Preparing for Installation
Thumper should be in an entirely vanilla state before installing Aurora. To do this, perform the following:
1. Locate the Thumper install directory.  
    1. Open your Steam library, right click on Thumper, open Properties  
![image](https://github.com/user-attachments/assets/85224b51-0873-4160-854b-25482ed030f3)
    2. Go to "Installed Files", then Browse  
![image](https://github.com/user-attachments/assets/901f8a75-616f-42d0-9e3d-1b918dfccbc9)
2. Delete the `cache` directory here  
![image](https://github.com/user-attachments/assets/d4b23a68-01f7-4e25-8fd5-463109951f1a)
3. Then "Verify integrity of game files" in Steam  
![image](https://github.com/user-attachments/assets/aee723c0-c096-4185-b573-45d987adb910)
4. You are ready to proceed with installing Aurora.


## Initial Installation
Aurora is installed inside Thumper's install directory. This is typically `C:/Program Files (x86)/Steam/steamapps/common/Thumper`, but you may have installed it elsewhere (Refer back to `step 1` above to find it). Simply download the [`.7z` release package](https://github.com/anthofoxo/aurora/releases) and extract it directly into Thumper's working directory, using 7zip's "Extract Here" function. Make sure it does not end up in a subfolder.  
![image](https://github.com/user-attachments/assets/04f75bb4-dfa0-44c3-83f3-3195c8a80b96)  
You will be asked to overwrite the `steam_api64.dll`. Choose "Yes".  
![image](https://github.com/user-attachments/assets/1e7e0bce-e38f-4003-8064-bb550e1215c6)


### Unpack game files
This only needs performed one time after installing Aurora. Using the Unpack window, simply click all the unpack buttons 1 time.  
![image](https://github.com/user-attachments/assets/09592f8d-8e3b-4103-862b-2d49e4abb9c0)


## Using Aurora
Aurora is injected as part of the Thumper runtime. To access Aurora simply launch Thumper. Either via steam or directly opening the executable.

Aurora mods are reordered and enabled/disabled using the Launcher GUI. Items at the top of the list are loaded before items below. This means that if 2 or more mods attempt to alter the same content, the last one in the list will apply.  
![image](https://github.com/user-attachments/assets/2d93fd6d-3696-4202-83a4-ce2036963c67)  

Once your mods are configured, press "Launch Thumper" and enjoy!  
Refer to [this section](https://github.com/anthofoxo/aurora/wiki/Custom-Levels) for how to obtain and load custom levels.

## Removing Aurora  
If you no longer want Aurora to open with Thumper, rerun the "Verify integrity of game files" in Steam.  
You can then delete the `mods` and `aurora` folders in the Thumper install folder.