**NOTE**: make sure you cloned / synced / downloaded the latest framework version from this GitHub repository.

### General notes
- Naming convention: [7R]Mission_Name

### 1. Creating your mission in Arma
To get started you have to first make a new mission in Arma by opening the editor.

1. Open the Arma editor
2. Save the mission **(use the naming convention)**

**IMPORTANT: DO NOT SELECT "Binarize the Scenario File"**

![](https://puu.sh/A0nRQ/a7dbc7d90f.png)
![](https://puu.sh/A0nZX/5999f5eb74.png)

https://puu.sh/A0nRQ/a7dbc7d90f.png

### 2. Adding the framework to your mission

1. Open Explorer and move to your _Arma 3_ folder in your _Documents_. For me it would be _C:\Users\Sigfried\Documents\Arma 3_
2. Open the missions folder
3. You should now see another folder with the same name as you named your mission, open it.

Your mission folder should contain a file called _mission.sqm_. This file holds everything you place and set in the editor. Don't change anything in that file.

![](https://puu.sh/A0ogM/a1079c343d.png)

**NOTE:** there should also be a dot with the map name at the end. This is how Arma identifies which map you are making a mission on. So it's important you do not remove it.

3. Open a new window, locate and open the folder where you downloaded this repository to. It should look like this:

![](https://puu.sh/A0osZ/8f56a63e11.png)

Don't worry if you do not see the _.git_ folder. This will only appear if you have cloned the code using a git tool.

4. Open the _Framework Files_ folder and **COPY** its contents to your Arma 3 Mission folder (see step 2).

![](https://puu.sh/A0oK6/b15fca3c04.gif)

5. Now your framework is installed!

### 3. Placing the base composition

1. Open your mission in Arma
2. In the right sidebar click "compositions" (second from the left) or press F2.
3. Navigate to custom (last item)
4. Select 7R Base

![](https://puu.sh/A0NxH/c866544bd3.png)
![](https://sigfriedsimages.b-cdn.net/arma3_x64_2018-04-11_11-43-05.png)

### 4. Adding the loadouts to your mission

1. As in step 2.3, locate the folder where the repository is at.
2. Open the loadouts folder
3. Choose which loadout folder you want to use and open it
4. **COPY** its contents (without the TXT files) to the loadouts folder in your mission folder

![](https://puu.sh/A0p4E/27ad3fa3f1.gif)

5. Open the TXT files from the loadout preset folder.
   - The content in the add_action.txt file will go into the uniforms box' _init_ textarea.
   - The content in the BigBox.txt file will go into the big box' _init_ textarea.

![](https://sigfriedsimages.b-cdn.net/2018-04-11_11-49-18.gif)

6. Open the 7R_Equipments folder in the loadout presets folder
7. Copy the 7R_EQ.sqf file from the _Framework-master/loadouts/7R_Equipments_ folder to your mission's loadout folder
8. In the _Framework-master/loadouts/7R_Equipments_ find and open the TXT file corresponding to the loadout used in your mission and copy its contents to the equipment box _init_ textarea
9. Test it out in Arma.

***

**THIS PAGE IS NOT COMPLETE YET**