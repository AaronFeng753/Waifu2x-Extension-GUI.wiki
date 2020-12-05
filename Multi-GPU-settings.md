### ⚠⚠⚠Currently the English Wiki is roughly translated from Chinese Wiki using Google Translate. I will fix those errors later.⚠⚠⚠
## How does the multi-graphics of this software distribute load:
```
Suppose you have enabled three graphics cards: A, B, C
We treat each thread as a separate task, then these tasks will be distributed among the three graphics cards in turn.

When there is only one task, the task is first handed over to A, and after the processing of A is completed, the next task is handed over to B, in turn.

When there are multiple tasks, such as 5, then in the order of ABC, each graphics card gets a task, and the remaining two are assigned to A and B in the second round.
When the five tasks are assigned, the assignment will be suspended until one task is completed.At this time, the next task will be handed over to C, and the next task will be handed over to A. In short, it is such a turn.

Therefore, first of all, we recommend that after enabling multiple graphics cards, the number of threads must be greater than the number of graphics cards, so that all graphics cards can get the load and run at the same time. Second, when you have multiple identical graphics cards, the recommended number of threads is the number of graphics cards. Multiples so that the load is evenly distributed to each graphics card.
```
## Explain the multi-graphics mode of each engine:
### 1.Ncnn-vulkan series engine & Waifu2x-Converter
`Waifu2x-ncnn-vulkan, SRMD-ncnn-vulkan, RealSR-ncnn-vulkan, Waifu2x-Converter`

Because the multi-graphics settings of the Ncnn-vulkan series engine & Waifu2x-Converter are basically the same, so in this article, Waifu2x-Converter is used as an example to explain:
```
First, how to enable multiprocessors:
1. Click [Output Processor List] to get the list of currently available processors.
2. At this time, if the number of available processors in the processor list is greater than or equal to 2, you can check [Enable Multiprocessor].

After multi-processor is enabled, the original specified processor settings and block size settings will be automatically invalidated and need to be adjusted in [Processor Settings (Multiprocessor)].

By changing [Processor ID] and adjusting [Enable] and [Block Size] on the right, you can control whether to enable the current processor and its block size.

Note: The processor in the setting of Waifu2x-Converter and the GPU in the setting of Ncnn-vulkan series engine basically have the same meaning, so just draw the calabash.
```
### 2.Anime4k engine
```
1. Check [GPU Mode], and select [Specify Graphics Card].
2. Click [List GPU] to get a list of available graphics cards.
3. Enter the graphics card configuration in the [GPUs:] single-line text box according to the format. (The specific format will be displayed when you hover the mouse over the text box for a while.)
4. After the input is complete, click [Verify] on the right of the text box to verify that the current input format is correct.
```
### 3.Waifu2x-Caffe
```
1. Switch [Processing Mode] to [GPU] or [cuDNN]
2. Check [Multi-graphics card]
3. Enter the graphics card configuration in the single-line text box to the right of [Multi-graphics:] according to the format. (The specific format will be displayed when you hover the mouse over the text box for a while.)
4. After the input is complete, click [Verify] on the right of the text box to verify that the current input format is correct.
```