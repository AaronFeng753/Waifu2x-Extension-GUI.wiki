## Configure `Scale ratio` and `Denoise level`
Scale ratio: The maximum Scale ratio depends on the size of your PC's RAM and VRAM. If the Scale ratio exceeds the value that your PC configuration can withstand, the software will crash.

Denoise level: A higher Denoise level means that the image will be subjected to more aggressive noise reduction processing. Please note that when the image itself does not have much noise, if you apply aggressive noise reduction processing to the picture, the image will be blurred.

![配置放大倍数与降噪等级](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/ScaleAndDenoiseSettings_cn.jpg)

## 配置图像样式(waifu2x-ncnn-vulkan)
`请注意, 仅 waifu2x-ncnn-vulkan 支持切换图像样式, 其他引擎仅支持2D动漫样式.`

![配置图像样式](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/imageStyle_cn.jpg)

本软件支持两种图像样式 : 2D动漫 和 3D写实, 您可以根据图像内容来决定使用哪个图像样式.

举个例子, 当你要处理如下图所示的图片时, 您需要选择 2D动漫 图像样式

#### 2D动漫图片:

![2D动漫图片](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/2d_anime_image.jpg)

但是, 当您想处理下面两种图片时, 我们建议您使用 3D写实 图像样式.

#### 3D图片:

![3D图片](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/3D_image.jpg)

#### 现实生活图片:

![现实生活图片](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/Real-life_image.jpg)

## 开始处理文件 与 查看放大进度
添加文件与配置好参数后, 即可点击软件界面底部的 开始 以开始处理列表内的所有文件了.处理途中您可以随时点击 停止 以中断处理.

处理进度也将在软件界面底部显示.

![查看放大进度](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/StratAndProgress_cn.jpg)

## 修改块大小(当使用waifu2x-ncnn-vulkan引擎出错时)
当您的显存较小时, 使用waifu2x-ncnn-vulkan引擎会因为默认块大小过大而导致处理文件失败.

您可以尝试修改块大小到更小的值(例如 150, 100, 50)以避免显存不足.

![修改块大小](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/changeTileSize_cn.jpg)