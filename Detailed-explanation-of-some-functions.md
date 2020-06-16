# ⚠ Warning: The English version of the Waifu2x-Extension-GUI Wiki has not been updated for a long time, and may contain some errors. ⚠
## Custom resolution
Enter the resolution value, select a file in the file list, and click `Apply` to set the custom resolution value of the specified file. Select the file and click `Cancel` to cancel the custom resolution setting of the specified file.

![Custom resolution](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/CustRes_settings_en.jpg)

Within additional settings, you can switch the aspect ratio strategy for custom resolution.

![Aspect Ratio Settings](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/AspectRatio_en.jpg)

![Aspect ratio strategy](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/AspectRatioStrategy_en.jpg)

## Save the imgae as ".jpg"
The software saves the picture as ".png" by default, which takes up a lot of space. If you do not have high requirements for the picture quality, it is recommended to enable `Save as ".jpg"`.

If your storage space is not sufficient, we also recommend that you enable `Compress ".jpg"` at the same time, the loss of picture quality is small, but it can save a lot of storage space.

At the same time, you can adjust the `compressed ".jpg" image quality` in additional settings to reduce or increase the compression of .jpg. (The smaller the value, the worse the image quality after compression. It is recommended to use the default value.)

## Optimize ".gif"
Using Gifsicle to optimize GIF (Stores only the changed portion of each image), the loss of image quality is small, but it can save a lot of space, it is recommended to enable it.

## GPU ID (waifu2x-ncnn-vulkan)
Set waifu2x-ncnn-vulkan to use the specified GPU for calculation. It is recommended to use the default value `auto` (automatic detection).

But if you have multiple graphics cards and you want to specify the graphics card yourself, please click "Detect Available GPU ID" first, the software will automatically detect which GPUs are available and import the list, and then you can specify the GPU to perform the calculation.

![GPU ID](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/GPU_ID_en.jpg)

## File extension
When you find that the file format you want to work with cannot be added to the file list, you can add the file extension yourself in the additional settings.

Each extension needs to be separated by ":"

(There is no guarantee that the file format you add will be processed successfully)

![Add file extension by yourself](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/AddExt_en.jpg)