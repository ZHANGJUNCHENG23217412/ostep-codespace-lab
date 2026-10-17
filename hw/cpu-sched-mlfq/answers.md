# 第8章作业 (cpu-sched-mlfq)

## 第1题：./mlfq.py -n 3 -q 10 -l 0,100,0:0,100,0:0,100,0 -c
预测：3个作业同时到达，各需100秒，MLFQ有3个优先级队列，每个时间片10秒。
核对：运行结果如下：
- Job 0: response 0 - turnaround 280
- Job 1: response 10 - turnaround 290
- Job 2: response 20 - turnaround 300
- Average: response 10.00 - turnaround 290.00
## 第2题：./mlfq.py -n 3 -q 10 -l 0,200,0:0,200,0:0,200,0 -c
预测：3个作业同时到达，各需200秒，MLFQ有3个优先级队列，每个时间片10秒。
核对：运行结果如下：
- Job 0: response 0 - turnaround 580
- Job 1: response 10 - turnaround 590
- Job 2: response 20 - turnaround 600
- Average: response 10.00 - turnaround 590.00
## 第3题：./mlfq.py -n 3 -q 10 -l 0,100,3:0,100,3:0,100,3 -c
预测：3个作业同时到达，各需100秒，每运行3秒发起一次I/O（I/O耗时默认为5秒）。由于频繁的 I/O，作业会不断主动让出 CPU。在默认规则下，如果作业用完时间片配额，即使是因为等待 I/O，优先级也会降低。

核对运行结果：

Job 0: response 0 - turnaround 299

Job 1: response 3 - turnaround 301

Job 2: response 6 - turnaround 304

Average: response 3.00 - turnaround 301.33

分析：
观察执行轨迹（Execution Trace）可知，随着时间推移，作业最终都被降级到了最低优先级队列（PRIORITY 0）。这说明在默认规则下，频繁的 I/O 中断会导致作业无法在最高优先级连续运行足够长的时间，系统判定它们“消耗”了时间片，从而将其降级。最终导致整体的周转时间较长（300左右），且作业由于 I/O 阻塞，结束时间被拉长。

## 第4题：./mlfq.py -n 3 -q 10 -l 0,100,3:0,100,3:0,100,3 -S -c
预测：加上 -S 参数后，作业发起 I/O 且未用完时间片时，恢复执行后会保留在当前优先级队列，且时间片配额不受影响。这是一种防止 I/O 密集型作业被误降级的机制。

核对运行结果：

Job 0: response 0 - turnaround 298

Job 1: response 3 - turnaround 300

Job 2: response 6 - turnaround 303

Average: response 3.00 - turnaround 300.33

分析：
对比第3题，-S 参数的效果立竿见影。在执行轨迹中，所有作业始终维持在最高优先级队列（PRIORITY 2）中运行，没有发生降级。这是因为 -S（对应教材中的规则 4a/4b）保留了作业的时间片配额，使其不会因为发起 I/O 而被降级。这展示了 MLFQ 对 I/O 密集型（交互式）作业的偏好。此外，由于 3 个作业都挤在最高优先级且频繁进行 I/O 切换，系统产生了大量上下文切换，导致它们的平均周转时间依然在 300 左右，这说明了调度器需要权衡“响应时间”和“系统开销”