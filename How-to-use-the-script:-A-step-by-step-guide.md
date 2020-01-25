# How to use the script in your missions
An illustrated guide on how to include the script in your missions.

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

![](https://i.imgur.com/2hiy4zF.jpg)

As soon as the trigger is activated the bomb will detonate.

## Script parameters and examples:
### Parameters:
- `position`: the postion on which the explosion occurs, given as array with 3 entries, like the ones returned by the getPos function, if you followed the guide you can replace this with `getPos ObjectName`, where ObjectName is the variable name of the object you created
- `yield`: the explosive yield in kilotons, can be any floating point value, however due to lag you should only use values from 0.1 to 50 kT (The demo uses 0.3, 1, 2 and 7 kT)
- `marker`: 'true' or 'false', wether markers will be created on the map to show the size of the blast zones (red = 20psi, yellow = 5psi, gray = 1psi), used mainly for debugging
- `damage`: 'true' or 'false', wether the damage effects are used, if 'false' no damage is done, only visual effects are created

### Examples:
- `null = [getPos blast, 5, false, true] execVM "freestyleNuke\iniNuke.sqf";`
Creates a nuclear explosion with an equivalent of 5 kT at the postion of the object `blast`
- `null = [[3000,2000,0], 2, true, true] execVM "freestyleNuke\iniNuke.sqf";`
Creates a nuclear explosion with an equivalent of 2 kT at the postion [3000,2000,0] and marks the ranges of the blastwaves on the map
- `null = [getPos blast, 5, false, false] execVM "freestyleNuke\iniNuke.sqf";`
Creates a nuclear explosion with an equivalent of 5 kT at the postion of the object `blast`, which deals not damage and consist only of visual effects