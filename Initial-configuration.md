### ⚠⚠⚠Currently the English Wiki is roughly translated from Chinese Wiki using Google Translate. I will fix those errors later.⚠⚠⚠
### 1. Compatibility test
Compatibility tests will be automatically performed when the software is started for the first time, and after the test is completed, a window will pop up to let you choose whether you need the software to automatically configure the engine settings for you. The automatically configured engine settings may not be the optimal configuration, but in most cases Compatible with your PC, you can also manually adjust the configuration yourself later.
```
1. All plug-ins must be compatible with your PC, otherwise you cannot use all the functions of this software.
2. While all plug-ins are compatible with your PC, as long as there is an engine compatible with your PC, you can use all the functions of this software.
```
![RunCompatibilityTest_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/RunCompatibilityTest_en.jpg)

We recommend that you use the default waifu2x-ncnn-vulkan engine, but when the compatibility test results show that your PC is not compatible with it, it is recommended that you replace it with another engine that is compatible with your PC.

![SwitchEngine_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/SwitchEngine_en.jpg)

---
### ➡Next:[Add files](https://github.com/AaronFeng753/Waifu2x-Extension-GUI/wiki/Add-files)
---

### 2. Adjust font size (optional)
If you have enabled custom scaling for Windows and found that the fonts of this software are not displayed properly, you can try to modify the font size in the additional settings then restart the software.

![GlobalFontSize_en](https://raw.githubusercontent.com/AaronFeng753/Waifu2x-Extension-GUI/master/.github/Wiki/GlobalFontSize_en.jpg)

If the software font is too large or too small therefore you cannot see it at all, please close the software first, and then follow the steps below:

```
1. Open `software installation directory/waifu2x-extension-gui/settings.ini`
2. Find the item `GlobalFontSize=xx` and modify the value behind `GlobalFontSize=` to modify the global font size.
3. Find `CustFont_isEnabled=xxxx` and change it to `CustFont_isEnabled=true` to make the custom font settings take effect. Then start the software.
```