# Frequently-Asked Questions (FAQ)

## Turn off the PS3 controller:
Hold the center PS3 button for ~12 seconds, LED will shut off.


## Did You Know?: 
The emulators with graphic icons in the list are the "recommended" emulator for that particular system.  The emulators with plain text in the list are alternate emulators for that each particular system, and may work better for some games than others... try them out!  (For instance, `Final Fantasy 3` has serious musical accuracy issues on the recommended emulator, but plays perfectly on the `Snes9xNextPi2` emulator!)


## Set up your wifi connection:
1. Go to the `Settings` page (left PS3 controller icon, background is 8-bit Professor Farnsworth facing LEFT)
2. Select `WIFI_NETWORKS` and press X on the controller or ENTER on the keyboard
3. Use arrow keys up / down to select your network, press RIGHT arrow to configure
4. Set up your network, press F10 to save and then capital Q to quit.  Be sure to select `Automatically connect to this network` if you dont want to have to do this every time you reboot!
5. NOTE that the wifi network takes a long time to connect during startup, and may not be connected by the time the automatic Primestation update call takes place.  To retry updating the Primestation, just press START and then choose `QUIT`, and then `QUIT EMULATIONSTATION`, and it will automatically update and restart.


## To force a more intensive Primestation update at any time (ensure you are connected to the Internet first!):
1. Go to the `Settings` page (left PS3 controller icon, background is 8-bit Professor Farnsworth facing LEFT)
2. Enter the `SYSTEM` submenu
3. Choose the `FORCE_FRESH_PRIMESTATION_ONE_CHECKOUT_AND_UPDATE` entry


## PSX Analog Enable:
1. Start PSX emulator
2. `SELECT + L1` to get to RetroArch menu
3. `CIRCLE` for OK
4. Select `Options` with `CIRCLE`
5. Select `Core Options` with `CIRCLE`
6. For `Pad 1 Type` and `Pad 2 Type`, press `RIGHT` on the D-Pad to select `analog`
7. `SELECT + L1` to exit RetroArch menu


## To utilize cloud backup and restore of save states / srams / memory cards / etc:
1. On a web browser, go to http://mega.co.nz and sign up for a free cloud storage account (50GB!)
2. On the Primestation, go to the Settings page (left PS3 controller icon, background is 8-bit Professor Farnsworth facing LEFT)
3. Enter the `CLOUDBACKUP` submenu
4. Choose `MEGA_CLOUD_LOGIN`, when prompted enter the email and password you used for your mega.co.nz cloud storage account.  You should see a brief listing of standard folders such as Trash once your login is successful, although this won't be on the screen long.
5. Now, how you manage your saves is up to you:
6. `MEGA_CLOUD_BACKUP_ALL_SAVESTATES_AND_SRAMS` will simply do as it says and back up all your current saves to the cloud drive.  Any backups currently in the cloud will be lost as the archive is completely replaced (although one backup is kept for convenience).
7. `MEGA_CLOUD_RESTORE_ALL_SAVESTATES_AND_SRAMS` will simply do as it says and restore all your saves from the cloud drive, overwriting any conflicting game saves you have currently on the Primestation.
8. `MEGA_INTELLIGENT_CLOUD_SYNC_ALL_SAVESTATES_AND_SRAMS` will attempt to perform an intelligent, nondestructive cloud save backup / sync operation.  First, your Primestation saves are backed up and moved out of the way locally.  Then, any existing cloud saves are restored.  Then, the local save backup we just made is restored on top of the cloud saves, for an updated combination of the two.  Then, this set of saves is backed up to the cloud and left on the Primestation (it is essentially a restore and a backup performed intelligently).
9. After you make a backup, it is a good idea to go back to the web browser and log in to your mega.co.nz account to review; you should now see a `PrimestationCloud` folder, with a `PrimeStationSaveArchive.tar.bz2` (and possibly a backup as well of the previous archive, just in case).  
