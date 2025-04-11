# 打印任务信息
使用 [vTaskList](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-reference/system/freertos_idf.html#_CPPv49vTaskListPc)  使用提前是在 `sdkconfig` 中勾选两个项：

* [x] configUSE_TRACE_FACILITY  
* [x] configUSE_STATS_FORMATTING_FUNCTIONS

具体使用
```C
    // 创建一个较大的缓冲区
    char task_list_buffer[1024];

    // 调用 vTaskList 填充缓冲区
    vTaskList(task_list_buffer);

    // 打印任务列表
    printf("Task List:\n");
    printf("Task Name      State   Priority   Stack   Task Number\n");
    printf("%s", task_list_buffer);

```