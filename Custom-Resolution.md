The Hopefully Ultimate and Last WinDAS Good F*ckn Luck CRT Restoration Guide

If anyone has any questions, leave it in a comment or just send me a message for any further assistance.


Dell Ultrascan P1110 CRT.
Running a custom res of 1800 x 1440i at 150hz using CRU.
Guide here:
https://pastebin.com/jwhbyAhp

Prerequisites:

VMWare 
-https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html
-USB TTL RS232 Adaptor (https://www.amazon.com/gp/product/B07S7YSGVV/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
-VGA Cable into PC
-Sony Test Paturn.7z (https://drive.google.com/open?id=1lNDvTaTzWYfZIPwgzx7G5H0GXxFg7kjF)
-WinDAS VM.7z (https://drive.google.com/open?id=1SbcOShIjO-horyS8xTPfsFLyi_6rcLKV)
-Wordpad (In XP VM)
Order of pinout for USB Adapter into monitor.
Black - Gnd
Red - 5V
(RXD & TXD Swapped)
Green - RXD
White - TXD
1. Extract all contents to a folder labeled WinDAS
2. Use VMWare Virtual Machine Software for the installation and boot of the WinDAS Boot Disk
3. Plug in the monitor through VGA, then plug in the USB TTL Adapter into the PC side.
4. Make sure that when plugged in, go to Device Manager (Win + X) and check to see if COM Port 4 shows up before opening the VM.
5. Open WinXP VM through VMWare and the USB adapter should be detected as new hardware in XP after boot.
6. If you get a message about finding driver manually, there is a folder on XP Desktop for drivers.
7. When setting up the USB driver. Choose manually in Wizard > find the extracted folder root and it should install the correct driver for the XP VM to initialize the COM Port.
8. Once everything is plugged in, open WinDAS in XP.
9. FIRST Press F2 on keyboard and choose the corresponding model of your CRT.
10. Then double click the model number and hit OK. Then press F3 for config and it should bring up the option to choose COM Port used by the adapter. (Choose the corresponding COM Port that showed up in Device Manager from Step 4.)
11. I would say give the monitor a minute to warm up, and go over to File > Save Data Set > Save As Backup.dat. Then hit Go. (The monitor will turn off and just let the program do its thing.
(If the program crashes, open it up again and only choose Config, NOT Model Sel).
12. Now that the monitor data is saved to a dat file on the XP Desktop, you want to go over to Help > Expert > Viewer
(If the program crashes, make sure the USB device is plugged in and recognized by the XP VM).
13. Now that you have the viewer open, navigate to REG and look for the number value in the list for G2 (Mine was 191)
14. Keep note of that number and the numbers above and below it (This will help in for the next few steps locating the correct G2 Value in WordPad).
15. Now, make a copy of backup.dat
16. Take the copy of backup.dat > Right Click > Open With > Wordpad
17. Now that you are in Wordpad, keep note of the G2 value found and the number immediately above and below it from REG in Expert Viewer in WinDAS.
18. Look for the G2 Value
19. This step requires experimentation, but I would say lower the G2 value in Wordpad by 8 (ex. 191 to 183) IF your monitor is too bright.
20. Ctrl + S and navigate over to WinDAS > File > Load Data to Set and choose the saved "copy of backup.dat" that was just modified in Wordpad.
21. Hit Go. The monitor will turn off and start loading the data.
22. Once it is done, hit "ok" and check the monitors brightness, if still too high, adjust in increments of 4 and repeat from step 16.
23. From there, go ahead and start adjusting geometry and other values inside the program. (Make an additional copy before any further modification.)
I HOPE THIS HELPS EVERYONE!