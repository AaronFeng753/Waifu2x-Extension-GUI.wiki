### ⚠⚠⚠Currently the English Wiki is roughly translated from Chinese Wiki using Google Translate. I will fix those errors later.⚠⚠⚠
## 1. NCNN-Vulkan series engine
First, try to update your graphics card driver, please check the specific update method. After updating the graphics card driver, open the graphics card driver and check whether the current driver supports vulkan (that is, whether you can view vulkan Driver version and vulkan API version).

If the current driver supports vulkan but it still cannot be used normally, go to the official website to manually download the latest version of the beta driver and install it (my own AMD graphics card is only installed after the beta driver can be used normally), and then test again for compatibility with the ncnn-vulkan series engine.

If it is still not compatible, please uninstall and reinstall the graphics card driver and update the Windows system

It is still not compatible, you can try to switch the version setting of the waifu2x-ncnn-vulkan engine (obviously, this setting is only useful for the waifu2x-ncnn-vulkan engine)

If it still doesn't work, then replace the other engine.

## 2. GPU & cuDNN mode of waiuf2x-caffe engine
#### First of all, you need to have `NVIDIA` graphics card that supports CUDA`, Intel&AMD graphics card is definitely not supported.

1. Install [NVIDIA CUDA](https://developer.nvidia.com/cuda-zone), how to install it to search by myself, I don’t have an N card myself, and the test is done by someone else.

2. Install [NVIDIA cuDNN](https://developer.nvidia.com/cudnn). (May not need this step because cuDNN is built into the latest version)


## 3. waifu2x-converter & Anime4k
Install or reinstall OpenCL runtime.