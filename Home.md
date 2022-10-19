Welcome to the DeepRockGalacticLauncher wiki!

I got the feeling it was a good idea to have a small tutorial on how to use DRGLauncher.

![MainWindow](https://blackstar.solar/git/DeepRockGalacticLauncher/MainWindow.png)
This is the main program window. The two big buttons should require no explanation. I've left them in anyway because with the current system even kids might be desperate for a solution, and I honor the next generation.

Vault - Is the link to your save games that have been saved after each session. If this is your first time running the launcher, leave this button alone. I honestly can't remember if I coded protection. I should probably look into that ;)

Settings - Is more interesting because this window is what the program will present to the user when the program is first run. So lets look at that instead. (don't worry I will get back to the vault window, but most people will come here looking for help with the settings, so I better put that at the top.)

![SettingsWindow](https://blackstar.solar/git/DeepRockGalacticLauncher/SettingsWindow.png)
This window can be a bitch and keep telling you that you don't have permission to access the folder. Windows does it best to keep your files secure, which I suppose we should all be happy about. But as I'm a program that is trying to look at other files in the program files directory, windows think I'm trying to fool you into give up your personal data. I honestly couldn't care less. I made this to help people and get a month paycheck from my employer, so I'm not interested in your data. You can be completely sure I'm not touching any of it (if in doubt look at the source available). But that is none the less how Windows is interpreting my programs action.

The easy way to deal with all of the "You don't have access", is to run the launcher as an admin. I'm not saying you should do it, I would never recommend doing that for anyone - never trust code you don't know. But if you understand code, you can see in the source I'm merely trying to access the default install locations.

However it only seems to be an issue with the file browse dialog that is coded into .NET - The program can access most of it if you let the program look for the files itself, so please hit the button "Ain't nobody got time for that".

![FindPreReqWindow](https://blackstar.solar/git/DeepRockGalacticLauncher/FindPreReqWindow.png)
If you installed everything in the default location, this window should find everything on its own. If not click the button "Guided search", the program will tell you what it needs you to locate for it. Unfortunately it may still deny access. Again run as an admin and it should easily be fixed. I haven't tested this, but I suspect it is only required on the first run.

Let's go back to the main window. Assuming you have set up everything correctly. Then you can run DRG either through Steam or XBox. Depending on what you select you will see this screen.
![GameIsRunningWindow_1](https://blackstar.solar/git/DeepRockGalacticLauncher/GameIsRunningWindow_1.png)
This is the window that will take over when you are running the game (your output will be different). It will basically tell you what it is doing in the background.

Here the important part is, you will most likely not see this window before the game ends. The buttons will not enable before the game has ended completely. When it is done you can click either "Close the window" which will return you to the window where you can select which service to run DRG on. It may take a couple of seconds before this anything happens on this screen after leaving the game. Do not close the program because you feel like nothing happended. I'm running this on an NVMe and an X5950. The program will not move on until windows tell it DRG has been shutdown. Which may take a couple of seconds beyond you seeing the game has shutdown.

![GameRunningWindow_2](https://blackstar.solar/git/DeepRockGalacticLauncher/GameIsRunningWindow_2.png)
NOTE: Running the Xbox version will cause a counter to start. This is because on my machine XBox will still play around with your filesystem long after you've shut down the game and the program cannot do it's think until this has been completed. The default counter is set to 45 seconds. You are looking for the folderspy to add another 5 steps before it is complete. If these usually happen within say 20 seconds, then it is save to lower the delay to 20 seconds.

On my friends computer, this doesn't happen at all and it is done immediately. But then the program is not able to find the save file using what is it expecting. I have coded a different way to find the save. I should probably say that it will initially report that it cannot find the save, and then switch to the backup approach. If this happens to you and the Launcher is working for you, then I believe it is safe to lower the delay to 0.

**DO NO JUST LOWER THE DELAY TO ZERO, UNTIL YOU HAVE SEEN THE GAME NEVER WORK WITH THE FILE WHILE COUNTING DOWN AT LEAST 10 TIMES IN A ROW, AND NEVER DO IF YOU HAVE SEEN IT PROCESS FILES DURING THE COUNT DOWN EVEN ONCE.**

![VaultWindow](https://blackstar.solar/git/DeepRockGalacticLauncher/VaultWindow.png)
I promised to return to the vault.

Every time you exit the game (on either service). The launcher will create a backup of your most recent save. These are stored in the folder "Vault" under the install directory for the launcher. Over time these might pile up and thus you may need to remove the oldest. I haven't coded this into the Launcher because honestly space is cheap and if you find yourself willing to use this program, I bet you find your saves more important than free space. But the cool part about having a backup save made after each gaming session is that you can chose to recover a previous save (the screenshot should demonstrate how to).