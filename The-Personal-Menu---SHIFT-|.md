The personal menu is, well, personal. It's a good idea to work out what your most used VSTs are before you start working with the script. To add your own VSTs to this menu, follow these instructions:

Right click the script and select "Edit" (Or open it in a text editor)
Scroll down to the section marked as 

# +|::

NOTE: If | IS NOT the key next to shift, delete the | from the script, press the key next to shift **WITH SHIFT HELD DOWN!**

Underneath this, there will be the code that defines the menu itself.
It is split into 3 sections: **Instruments, Effects, and commands** 

By default, only Flex will be listed in the instruments section, and Reeverb 2 and Delay 3 in the Effects section. To add a new **Instrument**, Copy and paste the line:

`Menu, PersonalMenu, Add, FLEX, Flex`

Menu, PersonalMenu, Add,  - This is the code to make the list item - Don't bother changing it

FLEX - This is how the item is displayed in the list

Flex - This is to tell the script what plugin to load, but can say anything



EXAMPLE: Adding 3xOSC onto the list:

`Menu, PersonalMenu, Add, 3xOSC, Oscilator3x`

The last bit is completely changable, but I just prefer to use function names that reflect the use. 

# Step 2 - Loading the plguin

Scroll to the part that looks like this:

`Flex:`

`Send, {F8} flex {Enter}`

`Return`

Copy and paste this for each plugin you need to add. In this case, 3xOSC:

`Oscillator3x:`

`Send, {F8} 3xosc {Enter}`

`Return`

Here, the top section **MUST** match what the last section of the menu was.
Also, the plugin name inbetween F8 and Enter is what is directly typed into the F8 plugin selector on FL Studio. It needs to be lower case to work properly.


# Adding Effects:

Follow the first step for adding Instruments, except use the middle Effects section of the list instead. However, if a line has the 'Break' indicator, **DO NOT** copy and paste that line.

`Menu, PersonalMenu, Add, Parametric EQ 2, EQ2, +Break`

Then follow step 2 to add definitions.