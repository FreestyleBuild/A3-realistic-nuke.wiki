# How to use the script in your missions
An illustrated guide on how to include the script in your missions.

## Changes as of version 0.5.0
Due to the introduction of the Air Mode iniNuke.sqf now has a fifth parameter, which is optional. Calling the script like in previous versions still works, however you can now also use 

`null = [position, yield, marker, damage, airMode] execVM "freestyleNuke\iniNuke.sqf";`

where airMode can be:
- 0, to force normal explosion mode
- 1, to force Air Mode
- 2, to let the script itself decide depending on detonation height and yield, this is the default value
For more information look into the "Air Mode" section of the "Features" page of this wiki. 

## Changes as of version 0.3.0
The scripts now consists of 2 different folders, freestyleNuke and freestyleSimpleFire. Although not shown on the picture in Step 2, the folder freestyleSimpleFire has to be placed in the same directory as freestyleNuke, it shoudl appear right next to it. 

## Step 1
Create a new mission in the Editor:
![](https://i.imgur.com/DsiK4QM.jpg)

## Step 2
Copy the freestyleNuke folder into your mission folder. The mission folder is located under your documents in the folder "Arma 3 - Other Profiles\YourUsername\missions\YourMissionName" (or inder "Arma 3\missions\..." if you have not created a other profile):

![](https://i.imgur.com/xbG5oUw.png)

1. is your username
2. is the name of the mission you created
3. is where the "freestyleNuke" folder should be, since version 0.3.0 "freestyleSimpleFire" should also be there

## Step 3
Create an object and give it a variable name:
![](https://i.imgur.com/EOm2JyV.jpg)

## Step 4
Create a trigger and put this command in the "On Activation" field (explanation for the parameters below):

`null = [position, yield, marker, damage] execVM "freestyleNuke\iniNuke.sqf";`

alternative since version 0.5.0:

`null = [position, yield, marker, damage, airMode] execVM "freestyleNuke\iniNuke.sqf";`

![](https://i.imgur.com/2hiy4zF.jpg)

As soon as the trigger is activated the bomb will detonate.

## Script parameters and examples:
### Parameters:
- `position`: the postion on which the explosion occurs, given as array with 3 entries, like the ones returned by the getPos function, if you followed the guide you can replace this with `getPos ObjectName`, where ObjectName is the variable name of the object you created
- `yield`: the explosive yield in kilotons, can be any floating point value, however due to lag you should only use values from 0.1 to 50 kT (The demo uses 0.3, 1, 2 and 7 kT)
- `marker`: 'true' or 'false', wether markers will be created on the map to show the size of the blast zones (red = 20psi, yellow = 5psi, gray = 1psi), used mainly for debugging
- `damage`: 'true' or 'false', wether the damage effects are used, if 'false' no damage is done, only visual effects are created
- `arMode`: '0', '1' or '2', defaults to '2' if not given, wether to use Air Mode('1') or not('0') or let the script decide depending and altitude and yield ('2'), more information in the section "Changes as of version 0.5.0"

### Examples:
- `null = [getPos blast, 5, false, true, 0] execVM "freestyleNuke\iniNuke.sqf";`
Creates a nuclear explosion with an equivalent of 5 kT at the postion of the object `blast`, forces the use of the normal explosion effects
- `null = [[3000,2000,0], 2, true, true] execVM "freestyleNuke\iniNuke.sqf";`
Creates a nuclear explosion with an equivalent of 2 kT at the postion [3000,2000,0] and marks the ranges of the blastwaves on the map
- `null = [getPos blast, 5, false, false] execVM "freestyleNuke\iniNuke.sqf";`
Creates a nuclear explosion with an equivalent of 5 kT at the postion of the object `blast`, which deals no damage and consist only of visual effects
- `null = [getPos blast, 5, false, false, 2] execVM "freestyleNuke\iniNuke.sqf";`
Same as above as '2' is the default value for airMode
- `null = [getPos blast, 5, false, false, 1] execVM "freestyleNuke\iniNuke.sqf";`
Creates a nuclear explosion with an equivalent of 5 kT at the postion of the object `blast`, which deals no damage and consist only of visual effects, forced to be in airMode