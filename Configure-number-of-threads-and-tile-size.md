# ⚠ Warning: The English version of the Waifu2x-Extension-GUI Wiki has not been updated for a long time, and may contain some errors. ⚠
## Number of threads
The number of threads will determine how many engine threads will be opened when the software is processing multiple files.

For example, when the image thread value is 3 and the number of image files in the list is 6, only 3 engine threads will run simultaneously. When the number of GIF threads is 2, the number of GIF internal threads is 3, and the number of GIF files in the list is 3, 2 * 3 = 6 engine threads will be called at the same time. (Same video as GIF)

## Tile size
The tile size will determine how much video memory each waifu2x-ncnn-vulkan engine thread uses. The larger the value, the larger the amount of video memory used by each engine thread and the faster the processing speed.

## How to configure
The configuration of the number of threads and the size of the block will determine how much resources the software will use and the speed at which the software processes the file. Fast. But when the PC resources are insufficient, too many threads and too high tile size values will cause a crash. So you need to carefully configure the number of threads and tile size to try to reach a balanced state.