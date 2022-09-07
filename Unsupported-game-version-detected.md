### Error in question:
![image](https://user-images.githubusercontent.com/1501705/188927539-52119125-45f8-483e-93b9-1821da04753b.png)

***

**NOTE: This article has THREE solutions to this issue. You must try the first one BEFORE trying the second one.**

## First solution
1. Launch **Steam** on your computer

![image](https://user-images.githubusercontent.com/1501705/188928190-ef238246-243d-4433-aaa1-96d95b0b9e10.png)

2. Find a big **"Library"** label at the top and click it.

![image](https://user-images.githubusercontent.com/1501705/188928236-0b73bb8b-5c02-4afa-88f0-e836c62a37f6.png)

3. Find **Euro Truck Simulator 2** or **American Truck Simulator** in the list on the left.

4. Right-click on the game in question and click **"Properties..."**. 

![image](https://user-images.githubusercontent.com/1501705/188931350-dabd1119-f120-4c61-bc00-0fc40242a15b.png)

5. Click on Betas tab on the left.

6. In "Select the beta you would like to opt into" dropdown choose the desired beta version. For most of the time, it should be set to **None**. If SCS Software updated their game and TruckersMP do not support this version yet, you will have to select a `temporary_X_XX` version. In order to know what exact version to select, ask in [#support](https://discord.com/channels/307433337126125568/307485773991510017) channel of TruckersMP official Discord or consult the [official Knowledge Base article](https://truckersmp.com/kb/26). _The chances are that people who sent you a link to this article already mentioned the version you need to select._

![image](https://user-images.githubusercontent.com/1501705/188931572-02d615d4-3707-4b8b-a277-0069da4b3c65.png)

7. If the version there is the one required already, please proceed immediately with the next solution below. Otherwise, close the window and follow the next step.

8. At the bottom of Steam window, you will see Downloads label, click on it.

![image](https://user-images.githubusercontent.com/1501705/188935759-adb521a9-82a5-4f34-ac5e-15182a5e07ca.png)

9. If you see the game updating / patching, you need to wait for it to complete before proceeding further. 

10. Try to launch TruckersMP again. If nothing changed, please proceed with the next solution below. If TruckersMP works, you're done with this article.

***

## Second solution
1. Download TruckersMP launcher installer from [here](https://truckersmp.com/download), do not launch it yet.

2. Launch **Steam** on your computer

![image](https://user-images.githubusercontent.com/1501705/188928190-ef238246-243d-4433-aaa1-96d95b0b9e10.png)

3. Find a big **"Library"** label at the top and click it.

![image](https://user-images.githubusercontent.com/1501705/188928236-0b73bb8b-5c02-4afa-88f0-e836c62a37f6.png)

4. Find **Euro Truck Simulator 2** or **American Truck Simulator** in the list on the left.

5. Right-click on the game in question and click **"Browse local files..."**. 

![image](https://user-images.githubusercontent.com/1501705/188928485-b897184e-faf5-4c34-b9c8-9aff55866ba6.png)

6. The folder will open in a new Explorer window. Make sure it has `bin` folder populated.
_TODO: Screenshot of the folder with English UI_

7. Right-click on the address bar (at the top of the folder window). From the context menu, select **"Copy address as text"**. _Do not copy anything else from this moment!_
_TODO: Screenshot of the folder with English UI_

8. Launch TruckersMP launcher (from step 0). Follow the installation process as usual. On **"Please select your Euro Truck Simulator 2 / American Truck Simulator"** step, paste the path you have copied on step 6 (Right-click -> Paste or `Ctrl+V` on keyboard). You will see the path populated in the input field.

![image](https://user-images.githubusercontent.com/1501705/188930300-83eb38ab-6cb4-4358-824c-dc9578fe284e.png)

9. Continue with the installation.

10. Try to launch TruckersMP again. If nothing changed, please proceed with the next solution below. If TruckersMP works, you're done with this article.

***

### Third solution

1. Proceed with steps 1-7 from the Second solution above. In result, you will have a game path copied.

2. Hit `Win + R` simultaneously on your keyboard. The "Run" window will appear.
_TODO: here and down - Screenshot of the Run window with English UI_

3. In "Open:" input type `regedit`. Hit Enter or OK button.

4. The Registry Editor window will appear. On the left of the window, proceed to the following folders in this exact order: `HKEY_LOCAL_MACHINE`, `SOFTWARE`, `TruckersMP`. Click on a small arrow to the left in order to open these folders. _Do note that Registry Editor "folders" doesn't work like folders in Explorer._

5. If you do everything correct, to the right you will see up to 4 entries. `(Default)` and `InstallDir` will always be there, `InstallLocationATS` and/or `InstallLocationETS2` will be there if you have ever installed TruckersMP for these games.

6. Find the `InstallLocation` for the game in question and double-click on it.

7. The "Edit String" window will appear. In "Value data" input, delete all the symbols, then paste the folder path you've copied in Step 1. Hit OK.

8. Try to launch TruckersMP again. If nothing changed, you will need to send a [Support ticket](https://truckersmp.com/support/ticket/create). If TruckersMP works, you're done with this article.
