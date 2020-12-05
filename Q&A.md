### ⚠⚠⚠Currently the English Wiki is roughly translated from Chinese Wiki using Google Translate. I will fix those errors later.⚠⚠⚠
## My graphics card is OLD and I want to use waifu2x, but it is too slow, what should I do?
```
Switch to Anime4k engine, enable [ACNet] algorithm of Anime4k engine, enable [HDN mode], enable [GPU mode].
If it is still slow, you can enable [Quick Mode] (affects the image quality).
Almost can get the effect of waifu2x low noise reduction intensity, but the speed is much faster.
```

## Can the generated file have no suffix (preserve the original file name)?
Enable the output path, then check `Keep original file name`.

## Why sometimes the ETA and remaining time displayed by the software are incorrect?
My algorithm is not well written, but I am too lazy to change it, and it is not unusable. Regardless of whether it is displayed correctly, it does not affect the processing of the file.

## Can it be adapted to Linux (macOS) system?
[➡ Click the link to view the answer](https://github.com/AaronFeng753/Waifu2x-Extension-GUI/issues/127)

## After turning on the multi graphics card, the speed is slower (or unchanged)?
```
1. Your multiple graphics cards include integrated graphics. It is well known that integrated graphics are generally much slower than discrete graphics, so when processing video or GIF, you will need to wait for the integrated graphics and extend the processing time. You can disable the integrated graphics.

2. The number of threads is too small. The multi-graphics strategy of this software is to evenly distribute the load to multiple graphics cards. For example, your graphics card `GTX 10xx` has a relatively strong performance. Before the single graphics card gave 8 threads, it was just full. But now that you have enabled two `GTX 10xx` graphics cards, there are still 8 threads, and these 8 threads are actually 4 threads of a `GTX 10xx` graphics card, which leads to both `GTX 10xx` graphics cards. Not full. So increase the number of threads (for example to 16) so that both `GTX 10xx` graphics cards can run at full load.
```

## Why do I always get a donation reminder?
#### The program is not popped out of a stone, it is written by human programmers. We also need money 💷 to buy food 🍚.

## Why not add a decimal point to the magnification???
There is a custom resolution, and support for maintaining the aspect ratio, there is no need to repeat the wheel.

## When using the Anime4K engine to process an image, random lines appear on the image?
Update the graphics card driver to the latest version. I have encountered this problem myself, and it was solved after updating the driver.

## Why Drag and Drop is not working?
1. You start the program with administration permission
2. The software is processing files right now
3. You installed the software in some special folders under the C drive. The software must obtain administrator permission to run normally, but the administrator permission will prevent Drag and Drop from working properly.

## Why the numbers in the software are garbled symbols?
[➡ Click the link to view the answer](https://github.com/AaronFeng753/Waifu2x-Extension-GUI/issues/15#issuecomment-588102768)

## The quality (sound quality) of the output video is lost?
[➡Click the link to view the answer](https://github.com/AaronFeng753/Waifu2x-Extension-GUI/wiki/Detailed-explanation-of-some-functions#video-custom-settings)

## Cannot keep the transparent (alpha) channel of PNG images???
Turn on automatic alpha channel detection in additional settings.

And, the Anime4K engine does not support processing the Alpha channel (as long as he does not support it, all others support it), so it is useless to turn on automatic detection.It is recommended to use other engines to process pictures.

## Cannot repeatedly process the completed file??
[➡ Click the link to view the answer](https://github.com/AaronFeng753/Waifu2x-Extension-GUI/issues/47#issuecomment-593093747)

## Why when opening this program, closing one will cause the others to be closed?
The software comes with multi-threaded adjustment, you don't need to open more. Forced shutdown is to prevent the program from staying in the background. If you firmly do not adjust the thread settings, you must open more, it is recommended to use other software.

## Why has the CPU been full of graphics cards but no response?? Well, can I use the graphics card??
When dealing with GIFs and videos, ffmpeg will be called to split the video and gif at the beginning. At this time, only the CPU will be used. Officially start to enlarge the noise reduction to use the graphics card.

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

If the software font is too large or too small therefore you cannot see it at all, please close the software first, and then follow the steps below:

```
1. Open `software installation directory/waifu2x-extension-gui/settings.ini`
2. Find the item `GlobalFontSize=xx` and modify the value behind `GlobalFontSize=` to modify the global font size.
3. Find `CustFont_isEnabled=xxxx` and change it to `CustFont_isEnabled=true` to make the custom font settings take effect. Then start the software.
```