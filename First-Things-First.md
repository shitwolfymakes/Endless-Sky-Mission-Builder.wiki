First off, thank you so much for taking the time to use ESMB. I made this because I didn't want to muck around with the text files, and I hope it helps you make missions better and faster!

# Application Layout

When you first open the application, you will see this screen:
![](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/blob/master/docs/images/ESMB_Main_Menu.png)

ESMB is broken up into 3 main sections:
1. The [option frame](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/wiki/First-Things-First#1-the-option-frame)
2. The [center frame](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/wiki/First-Things-First#1-the-center-frame)
3. The [mission frame](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/wiki/First-Things-First#1-the-misison-frame)

![](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/blob/master/docs/images/ESMB_MM_Breakdown.png)

### 1. The option frame
The option frame contains a few important pieces of functionality

To select the mission you want to work on, click the dropdown menu:
![](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/blob/master/docs/images/MissionSelector.png)

To modify the file in various ways, click one of the buttons:
![](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/blob/master/docs/images/OptionFrame.png)
* New Mission - Creates a new mission, and makes that the active mission
* Save Mission File - Saves all missions to a single file, the file can then be added to a plugin to test in-game
* Open Mission File - Opens a mission file for editing
* Compile Mission - Saves the data the user has entered into the active mission, then displays what the formatted text will look like in the [mission frame](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/wiki/First-Things-First#3-the-mission-frame)
* Help - Links to the Endless Sky "Creating Missions" wiki page
### 2. The center frame
The center frame is where the most user interaction takes place. From here, we can pick which top level fields our mission will have. An explanation of what all these fields mean can be found [here](https://github.com/endless-sky/endless-sky/wiki/CreatingMissions#basic-mission-characteristics).

`IMPORTANT: You cannot edit any of the fields until you activate the checkbox to the right of it's label. This tells the compiler to use the data you enter.`


![](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/blob/master/docs/images/CenterFrame.png)

### 3. The mission frame

The mission frame is where ESMB displays a preview of what the output will look like. Upon opening ESMB, you will see a welcome page with some useful notes.
![](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/blob/master/docs/images/DefaultMissionFrame.png)

After you've opened, compiled, or saved a file, the mission frame will update. It will display the formatted text of whatever mission you are currently working on. There is no way to interact with the mission frame, it is only a display.

Example:
![](https://github.com/shitwolfymakes/Endless-Sky-Mission-Builder/blob/master/docs/images/MissionFrame.png)