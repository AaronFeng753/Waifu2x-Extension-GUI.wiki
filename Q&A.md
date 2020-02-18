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

## Software fonts are not displayed properly and nothing is clear?
If you have enabled custom scaling for Windows and found that the software fonts are not displayed properly, you can try to modify the font size in the additional settings and restart the software

! [Adjust font size] (https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/ChangeGlobalFontSize_cn.jpg)

If the software font is too big or too small and you ca n’t see it at all, please close the software first, and then open the software installation directory / waifu2x-extension-gui / settings.ini

Find the item `GlobalFontSize = xx`, modify the value after` GlobalFontSize = `, you can modify the global font size, and it will take effect after opening the software.