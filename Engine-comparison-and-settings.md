### ⚠⚠⚠Currently the English Wiki is roughly translated from Chinese Wiki using Google Translate. I will fix those errors later.⚠⚠⚠
## Engine comparison
`The evaluation of the speed and image quality of each engine and algorithm in this article is only based on its running status on my computer and my subjective view, for reference only.`
#### 1. Speed ​​(from fast to slow):
```
1. Anime4k
2. Waifu2x-caffe(GPU & cuDNN)
3. Waifu2x-ncnn-vulkan
4. SRMD-ncnn-vulkan
5. waifu2x-converter
6. RealSR-ncnn-vulkan
7. Waifu2x-caffe(CPU)
```
#### 2. Picture quality (from good to poor):
```
1. Waifu2x-ncnn-vulkan, RealSR-ncnn-vulkan, Waifu2x-caffe
2. waifu2x-converter & SRMD-ncnn-vulkan
3. Anime4k(ACNet)
4. Anime4k (original version)
```
#### 3. Supported image styles
```
Support both 2D anime and 3D realism: Waifu2x-ncnn-vulkan, Waifu2x-caffe, SRMD-ncnn-vulkan
Only supports 2D anime: waifu2x-converter, Anime4k
Only supports 3D realism: RealSR-ncnn-vulkan
```
## Detailed engine settings:
#### Multi-graphics card settings are not explained in this article, click to read [➡Multi-graphics card settings](https://github.com/AaronFeng753/Waifu2x-Extension-GUI/wiki/Multi-GPU-settings)
### 1. Ncnn-vulkan series engine
`Waifu2x-ncnn-vulkan, RealSR-ncnn-vulkan, SRMD-ncnn-vulkan`
```
Block size: This value affects the amount of video memory. The larger the value, the more video memory is occupied and the faster the processing speed. Conversely, the less video memory is used, the slower the processing speed. When the block size value is too large, it will cause a crash.

GPU ID: Used to specify the graphics card. By default, the software will automatically select the graphics card for calculation. You can also specify the graphics card by modifying the GPU ID setting. Before modifying the GPU ID setting, please [Query available GPU ID] to obtain List of available GPU IDs.

TTA: Enabling TTA (test-time augmentation) can slightly improve the image quality, but it will greatly increase the processing time. It is not recommended to enable it.

Model: The model will determine the style of the engine when processing the image.The effect of different models on image processing will be slightly different.We recommend that you use the default model.

Version: Only Waifu2x-ncnn-vulkan supports switching versions. We recommend that you use the latest version by default. When the latest version is not compatible with your PC, switch to another version. Note that no version other than the latest version supports Alpha processing. aisle.
```
### 2. Waifu2x-Converter
```
Block size: This value affects the amount of video memory. The larger the value, the more video memory is occupied and the faster the processing speed. Conversely, the less video memory is used, the slower the processing speed. When the block size value is too large, it will cause a crash.

Processor: Used to specify the processor. By default, the software will automatically select the processor for operation. You can also specify the processor by modifying the processor settings. Before modifying the processor settings, please [Output Processor List] To get a list of available processors. (The processor here refers not only to the CPU, but also to the GPU)

TTA: Enabling TTA (test-time augmentation) can slightly improve the image quality, but it will greatly increase the processing time. It is not recommended to enable it.

Force OpenCL to be enabled: Force OpenCL to be enabled on the Intel platform.

Disable GPU: literally, disable GPU.
```
### 3.Anime4k
```
ACNet: Enable the ACNet algorithm to improve the image quality, which will directly replace the original Anime4k algorithm. The effect of the ACNet algorithm is similar to the waifu2x algorithm with a low noise reduction level, but it is much faster.

HDN mode: Enhance the noise reduction effect of ACNet algorithm.

Fast mode: Increase processing speed at the expense of partial image quality.

GPU mode: Enable GPU acceleration, which can significantly increase processing speed in most cases.

Specify graphics card: Specify the graphics card used in the calculation. You can specify multiple graphics cards at the same time to call the simultaneous calculation of multiple graphics cards. Before configuring the specified graphics card settings, [List GPU] to see which graphics cards are currently available.

Processing times & edge refinement times & edge refinement strength: literally.

Processing intensity: The higher the value, the sharper the picture.

Pre-processing: Add a filter to the picture before zooming in to improve the picture quality, it is recommended to use the default setting.

Post-processing: After the picture is enlarged, add a filter to the picture to improve the picture quality, it is recommended to use the default setting.
```
### 4.Waifu2x-Caffe
```
Processing mode: Which method is used to process the image, CPU mode is super slow and not recommended, while GPU mode and cuDNN mode use Nvidia graphics card to process the image.

2D anime (3D realistic) model: The model used when processing 2D anime (3D realistic) style images. Different models have different processing styles. It is recommended to use the default model.

GPU ID: Specify the graphics card used when [GPU mode and cuDNN mode] are enabled.

Batch size & split size: the two will determine the amount of threads used when processing images, similar to the block size parameters in other engines, the total amount of video memory used is about [batch size * split size], the larger the split size, the more video memory used More, the higher the batch size value, the more data is submitted to the graphics card at one time, for example, the batch size is 2, then 2* split size data amount is submitted at one time.
```