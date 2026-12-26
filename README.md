![Prop Image](ReferenceImages/Main.jpg)

# [Parts List](https://docs.google.com/spreadsheets/d/1MVC14oVv8E3OlCgb4homlW5kT9FFThr87xOLqhTG3c0/edit?usp=sharing)

# Schematic
![Schematic](ReferenceImages/Schematic.png)

## Installation
# Method 1: Flash the image
Download the [image file](https://drive.google.com/file/d/1ttSQR0jWQZAj8GQv6ZSu39XHWoFTwpZ5/view?usp=sharing) from Google Drive.\
Flash the image onto the MicroSD with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/).\
Insert into Raspberry Pi Zero (it will take a while to initialize).

# Method 2: Build
Windows: 
`python -m pip install -r requirements.txt`\
Linux:
`sudo python3 -m pip install -r requirements.txt`\
Create a base flash with [Raspberry Pi Imager](https://www.raspberrypi.com/software/), then import your files using SSH.

# How to make a tool/mode
    name - The name dispalyed on the tool
    sounds - A list of sound filenames that this tool plays
    sound_order - The order in which the sound is played (default is random)
        can be 'random' or 'selective'
    sound_overlap - Plays sounds over each other when the tool is fired (default is on)

    descriptions - A list of tool descriptions to display on the screen after each fire is triggered
        This will by cycled through and looped, put 'null' if u want to have no description
    
    background - The background filename to display behind the toolgun text, image must be 240x320
    
    hold - If this tool can have its trigger held down to perform continues actions
    sound_replay - A replay timeout that after the set number of seconds will replay the sound
        Only works when 'hold' is enabled
    
    light - If the light at the end of the toolgun should light up when this tool is fired (default is true)
    motor - If the motor should spin when this tool is fired (default is true)