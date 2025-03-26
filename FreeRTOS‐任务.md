
# 关于任务的查询

```[c]
  // 初始化前任务数量
  printf("当前任务总量: %d\n", (int)uxTaskGetNumberOfTasks());
  // 当前任务名
  TaskHandle_t current_task = xTaskGetCurrentTaskHandle();
  printf("Current task: %p  - %s \n", current_task, pcTaskGetName(current_task));
```