# Converting commands using Brigadier Translator

There are two methods of converting old Minecraft commands to new ones.

### Single command conversion (NOT IMPLEMENTED YET)
Type your old command in the text field on the left and the 1.13 version will appear on the right. You cannot edit it, as it's an output. You can copy the command by clicking **Copy to Clipboard** below, or by ordinary methods.

Note: commands like `/testfor` will not convert completely, as `/testfor` has been removed in favor of `/execute if`, which requires a command to run if the criterion is met.

### .mcfunction conversion (NOT IMPLEMENTED YET)
Click the **Open .mcfunction** button in the bottom-left. Select a function file to convert and click OK. Brigadier Translator will automatically convert the commands to the new format and (if enabled in the settings) create a copy of the old file. 

The program will also notify you of any errors that might've occurred during the conversion.