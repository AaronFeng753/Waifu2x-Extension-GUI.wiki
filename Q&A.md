# ⚠ Warning: The English version of the Waifu2x-Extension-GUI Wiki has not been updated for a long time, and may contain some errors. ⚠
## Topaz Video Enhance AI & Gigapixel AI is much better than this, why anyone need this?

This is a `free & open-source` software, meanwhile Topaz Video Enhance AI & Gigapixel AI together costs 300 USD.

Therefore, if you think a `free & open-source software` should be much better then a `300 USD` paid software, why don't you build one right now(and don't forget to make it `free & open-source`)? Or else keep your mouth shut.

## Drag and Drop is not working?
1. You start the program with administration permission
2. The software is processing files right now
3. You installed the software in some special folders under the C drive. The software must obtain administrator permission to run normally, but the administrator permission will prevent Drag and Drop from working properly.

## Where are the generated files?
The generated file will be saved in the same directory as the source file.

## Processing speed is too slow, what should I do?
Increase the number of threads appropriately. The most effective way is to clean up the cooling components or replace with new hardware.

## The quality of the generated image is lower than other waifu2x software?
Disable the ".jpg" compression option, or simply cancel the save target as .jpg

## The generated gif is too big, what should I do?
Enable optimization ".gif"

## The interface is too messy, can it be simpler?
Open additional settings, check the Always hide input path and Always hide settings, which is much simpler.

## It is clear that a file has been successfully added to the file list, other files can be processed normally, but a file just fails to be processed, what should I do?
When some files and their paths contain special characters, it may cause compatibility problems. It is recommended to change the folder or file name. Using English is the most compatible.

## When reading the saved list, the software is not responding?
This is because the list is too long, just wait for the software to process the entire list, without having to close the software.

## Time remaining and ETA (estimated completion time) are not accurate?
Indeed, my algorithm is not well written, it is really not accurate, unless you deal with pictures alone and do not process other types of files, the algorithm will be improved in the future.

## The aspect ratio of the image generated after custom resolution is incorrect?
Open the additional settings, and change the aspect ratio setting to Keep aspect ratio or Keep aspect ratio (expanded).

## Software fonts are not displayed properly?
If you have enabled custom scaling for Windows and found that the fonts of this software are not displayed properly, you can try to modify the font size in the additional settings then restart the software.

![GlobalFontSize_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/GlobalFontSize_en.jpg)

If the software font is too large or too small that you can't see it at all, please close the software first, and then open the `software installation directory / waifu2x-extension-gui / settings.ini`

Find the `GlobalFontSize = xx`, by modify the value after` GlobalFontSize = `, you can modify the global font size, and it will take effect after opening the software.