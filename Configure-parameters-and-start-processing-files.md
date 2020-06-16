# ⚠ Warning: The English version of the Waifu2x-Extension-GUI Wiki has not been updated for a long time, and may contain some errors. ⚠
## Configure `Scale ratio` and `Denoise level`
Scale ratio: The maximum Scale ratio depends on the size of your PC's RAM and VRAM. If the Scale ratio exceeds the value that your PC configuration can withstand, the software will crash.

Denoise level: A higher Denoise level means that the image will be subjected to more aggressive noise reduction processing. Please note that when the image itself does not have much noise, if you apply aggressive noise reduction processing to the picture, the image will be blurred.

![ScaleAndDenoise_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/ScaleAndDenoise_en.jpg)

## Configure image style(waifu2x-ncnn-vulkan)
`Please note that only waifu2x-ncnn-vulkan supports switching image styles, SRMD-NCNN-Vulkan supports all styles of images without switching image style, other engines only support 2D anime image style`

![ConfigImageStyle_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/ConfigImageStyle_en.jpg)

There are two image style : `2D Anime` and `3D Real-life`, you can choose the appropriate image style based on the type of image you want to process.

For example, if you want to process the image (anime) as shown below, you can switch the image style to `2D Anime`.

#### 2D Anime image:

![2d_anime](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/2d_anime_image.jpg)

However, when you want to process two kinds of images as shown below, we recommend that you switch the image style to `3D Real-life`.

#### 3D image:

![3D_image](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/3D_image.jpg)

#### Real-life image:

![Real-life](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/Real-life_image.jpg)

## Start processing files and view progress
After adding files and configuring parameters, you can click `Start` at the bottom of the software interface to start processing all files in the list. You can click `Stop` at any time during the processing to interrupt processing.

Processing progress will also be displayed at the bottom of the software interface.

![StartAndViewProgress_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/StartAndViewProgress_en.jpg)

## Modify Tile size (when using waifu2x-ncnn-vulkan engine error)
When your VRAM is small, using the waifu2x-ncnn-vulkan engine will fail to process files because the default Tile size is too large for your GPU.

You can try to modify the Tile size to a smaller value (for example, 150, 100, 50) to avoid insufficient VRAM error.

![ChangeTileSize_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/ChangeTileSize_en.jpg)