# 获取基本情况

```C
  int freeHeapSize = xPortGetFreeHeapSize();  // 当前堆剩余空间
  int numberOfTasks = uxTaskGetNumberOfTasks();  // 当前运行的任务总数
```

# 打印任务信息

打印的前提都是需要开启功能项，在 `sdkconfig` 中勾选两个项：

* [x] configUSE_TRACE_FACILITY  
* [x] configUSE_STATS_FORMATTING_FUNCTIONS

## 使用 vTaskList 一键打印
使用 [vTaskList](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-reference/system/freertos_idf.html#_CPPv49vTaskListPc)  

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

## 单独打印各任务水位线

```C
void print_all_tasks_stack_high_water_marks() {
    TaskStatus_t *tasks_status_array;
    volatile UBaseType_t num_tasks, i;

    // 获取任务状态数组
    num_tasks = uxTaskGetNumberOfTasks();
    tasks_status_array = malloc(num_tasks * sizeof(TaskStatus_t));
    if (tasks_status_array == NULL) {
        printf("Failed to allocate memory for task status array.\n");
        return;
    }

    // 填充任务状态数组
    num_tasks = uxTaskGetSystemState(tasks_status_array, num_tasks, NULL);

    // 遍历所有任务并打印堆栈高水位标记
    for (i = 0; i < num_tasks; i++) {
        TaskHandle_t task_handle = tasks_status_array[i].xHandle;
        UBaseType_t high_water_mark = uxTaskGetStackHighWaterMark(task_handle);

        printf("Task Name: %s, High Water Mark: %d\n", tasks_status_array[i].pcTaskName, high_water_mark);
    }

    // 释放内存
    free((void *)tasks_status_array);
}
```