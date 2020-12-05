### ⚠⚠⚠Currently the English Wiki is roughly translated from Chinese Wiki using Google Translate. I will fix those errors later.⚠⚠⚠
#### `The block size configuration will not take effect when you use the Anime4k engine`
## Number of threads
The number of threads will determine how many engine threads will be opened when the software processes multiple files.
```
When the picture thread value is 3 and the number of picture files in the list is 6, only 3 engine threads will run at the same time.
When the number of GIF threads is 3 and the number of GIF files in the list is 1, it is still calling 3 engine threads at the same time.
Because when processing GIF, the number of threads refers to the number of threads processing GIF internal frame pictures.
A GIF is composed of multiple frames of pictures, and three threads process frames inside three GIFs at the same time, rather than processing three GIFs at the same time.
(Video is the same as GIF)
```
When multi-graphics is enabled, the behavior of multi-thread scheduling is as follows:
```
Suppose you have enabled three graphics cards: A, B, C
We treat each thread as a separate task, then these tasks will be distributed among the three graphics cards in turn.
When there is only one task, the task is first handed over to A, and after the processing of A is completed, the next task is handed over to B, in turn.
When there are multiple tasks, such as 5, then in the order of ABC, each graphics card gets a task, and the remaining two are assigned to A and B in the second round.
When the five tasks are assigned, the assignment will be suspended until one task is completed.At this time, the next task will be handed over to C, and the next task will be handed over to A. In short, it is such a turn.

Therefore, first of all, we recommend that after enabling multiple graphics cards, the number of threads must be greater than the number of graphics cards, so that all graphics cards can get the load and run at the same time. Second, when you have multiple identical graphics cards, the recommended number of threads is the number of graphics cards. Multiples so that the load is evenly distributed to each graphics card.
```
## Block size
The block size will determine how much video memory is used by each engine thread.The larger the value, the larger the amount of video memory used by each engine thread and the faster the processing speed.

## How to configure
The configuration of the number of threads and block size will determine how many resources will be used by the software and the speed with which the software will process the files. Fast. But when PC resources are insufficient, too many threads and too high block size value will cause a crash. Therefore, it is necessary to configure the number of threads and block size carefully to achieve a balanced state.