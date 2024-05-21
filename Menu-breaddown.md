# A breakdown of predator menu and all it's features.
- [Leaderboard](#leaderboard-menu)
- [Vehicle](#vehicle-menu)
- [Auto-pilot](#auto-pilot-menu)

<a name="leaderboard-menu"></a>
## A breakdown of the 'Leaderboard' menu and all of it's features.

The 'leaderboard' menu is the first menu within predator, originally used as a development tool for me to test different features I was planning on incorporating, I decided that it was actually a very useful tool to keep, so I cleaned it up and left it in. Below are a list of the features within the 'leaderboard' menu and how to use them correctly.

- The leaderboard menu is the place on predator where you can find every single connected driver within your session with information on what car they are driving, what their name is, race position and more!
- Each driver has their own drop down (Image detailed below). Within each driver's drop down you are presented with a range of options such as: '_Spectate_', '_Steal Name_' and '_Teleport Too_'. 
- If the user is an AI car, you can do more: '_Force Jump_', '_Launch Up_', _Skid Off Track_' and '_Make retarded_'.</br>

**Driver Options**:<br>
> **Spectate**: Spectate the driver using your own camera.<br>
> **Steal Name**: Changes your name to that of the target.<br>
> **Teleport too**: Teleport your car inside the target's car.<br>

**AI Driver Options**:<br>
> **Force Jump**: Makes the target jump into the air vertically.<br>
> **Launch Up**: This is launch the driver vertically into the air.<br>
> **Skid Off Track**: This will fling the driver randomly off of the track.<br>
> **Make retarded**: This makes the driver have 0 skill and they struggle to drive in a straight line.<br>

**EXAMPLE IMAGE OF DRIVER OPTIONS + INFORMATION ABOUT EACH DRIVER**:
<div align="center">
<a href="https://discord.gg/fZDeS4vtqV">
<img src=https://github.com/Jay0Hx/predator/assets/119745695/b6769564-b7e1-45ef-bcb5-858c8523b205" alt="predator_file_structure">
</a> <br>
</div>
<cite>The drivers menu is one of the most useful within predator, with great options for gaining first place in any and all races. If you have any suggestion relating to adding features or fixing bugs for the leaderboard menu, please feel free to raise this in the 'suggestions' channel within my discord! </cite>

<a name="vehicle-menu"></a>
## Predator's vehicle menu and all of its features broken down.
- Within predator's vehicle menu you will find a range of features relating to vehicle manipulation.
- Every option is broken down into relevant lists, 'Gears', 'Fuel', 'Handling' and 'Vehicle relative position manipulator'. With-in this guide I will break down each drop down and detail each feature within.
- Any options that I wasnt able to easily fit within a category are listed below the dropdowns.<br>

**Gears**:<br>
> **Lock Selected Gear**: This will allow you to lock which ever gear you select in the chosen gear slider.<br>
> **Chosen Gear Slider**: This slider allows you to select which gear you would like to force the car into.<br>

**Fuel**:<br>
> **Freeze Fuel Amount**: This toggle button allows you to lock the fuel you have chosen on your slider.<br>
> **Fuel slider**: This slider let's you choose how much fuel you want in your car at any time.<br>

**Handling**:<br>
> **Optimal tire temperatures**: This will force the tires to be the correct temps at all times.<br>
> **Force DRS**: This will attempt to override server settings and allow your car to use DRS.<br>
> **Downforce slider**: Add downforce (in KG) to your vehicle, max is 1000KG.<br>
> **Power slider**: This will allow you to multiply your cars power above the base value.<br>
> **Braking slider**: This allows you to increase the braking power of your car and stop faster.<br>

**Vehicle relative position manipulator**:<br>
> **X Slider**: Move your car on the X axis. - Reset button sets value back to 0<br>
> **Y Slider**: Move your car on the Y axis. - Reset button sets value back to 0<br>
> **Z Slider**: Move your car on the Z axis. - Reset button sets value back to 0<br>
> **Trigger current values**: This will make your car move according to the values set in the X, Y and Z sliders.<br>
> **Lil squat**: Makes your car slightly squat.<br>
> **Squat**: Makes your car do a big squat.<br>
> **Hop**: Makes your car do a very small jump.<br>
> **Leap**: Makes your car do a big jump.<br>

**Other options**:<br>
> **Disable boy and engine damage**: Fixes your car every tick meaning you cant get physical or engine related damage.<br>

**EXAMPLE IMAGE OF WHAT THE VEHICLE MENU LOOKS LIKE**:
<div align="center">
<a href="https://discord.gg/fZDeS4vtqV">
<img src=https://github.com/Jay0Hx/predator/assets/119745695/f26c5410-9869-4085-b2d1-c403844d23b9" alt="predator_file_structure">
</a> <br>
</div>
<cite>The vehicle menu contains many useful features of which can be used to make your car the fastest on the track. If you are looking to remain undetected while using predator it is advised that you do not add too much braking, power or downforce as it can become pretty obvious when you are setting laps 20 seconds faster than everyone else.</cite>

<a name="auto-pilot-menu"></a>
## Welcome to the auto-pilot breakdown.
- This issue occurs when the directory/app-folder in named incorrectly.
- You need to ensure that the file you extracted is called 'predator'
- Your file structure should look like this: '_\common\assettocorsa\apps\lua\predator_'
**EXAMPLE IMAGE OF WHAT THIS ISSUE LOOKS LIKE**:
<div align="center">
<a href="https://discord.gg/fZDeS4vtqV">
<img src=https://github.com/Jay0Hx/predator/assets/119745695/b448ce45-e115-4ee9-a467-af76777c2154" alt="predator_file_structure">
</a> <br>
</div>
<cite>This is known issue due to how GitHub names files upon download.</cite>