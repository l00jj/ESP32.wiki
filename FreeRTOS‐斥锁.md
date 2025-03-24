在FreeRTOS中，`xSemaphoreCreateBinary()` 和 `xSemaphoreCreateMutex()` 虽然都是信号量，但它们的设计目的、行为机制和使用场景有本质区别。以下是它们的核心差异和阻塞行为的原因：

---

### **1. 设计目的**
| **信号量类型**         | **设计目的**                                                                 |
|-------------------------|-----------------------------------------------------------------------------|
| **Binary Semaphore**     | 用于任务间同步（如事件通知、中断与任务通信）或简单的互斥（不推荐）。         |
| **Mutex**                | 专门用于保护共享资源（**资源锁**），确保同一时间仅一个任务访问临界区。        |

---

### **2. 关键区别**
#### **(1) 初始状态**
- **Binary Semaphore**  
  - 初始状态为 **空（不可用）**，需要先调用 `xSemaphoreGive()` 释放后，才能被获取。
  - 示例：`xSemaphoreCreateBinary()` → 初始值为 0（需手动释放）。

- **Mutex**  
  - 初始状态为 **可用**，可以直接被任务获取。
  - 示例：`xSemaphoreCreateMutex()` → 初始值为 1（直接可获取）。

#### **(2) 所有权（Ownership）**
- **Binary Semaphore**  
  - 没有所有权概念：任何任务或中断都可以释放（Give）一个二进制信号量，即使它不是该信号量的获取者。
  - 示例：任务A获取信号量，任务B可以释放它。

- **Mutex**  
  - 严格的所有权机制：只有获取（Take）该互斥锁的任务才能释放（Give）它。
  - 示例：任务A获取互斥锁后，任务B无法释放它，否则会导致未定义行为。

#### **(3) 优先级继承（Priority Inheritance）**
- **Binary Semaphore**  
  - **不支持优先级继承**。若高优先级任务因等待信号量被阻塞，可能导致优先级反转问题。

- **Mutex**  
  - **支持优先级继承**。当低优先级任务持有互斥锁时，若高优先级任务等待该锁，低优先级任务的优先级会临时提升，避免优先级反转。

---

### **3. 阻塞行为差异**
#### **为什么 `xSemaphoreTake()` 后行为不同？**
- **Binary Semaphore**  
  - 如果信号量初始为空（值为 0），任务调用 `xSemaphoreTake()` 时会立即阻塞，直到其他任务或中断释放该信号量。
  - **典型场景**：任务A等待某个事件（如中断触发），任务B释放信号量唤醒任务A。

- **Mutex**  
  - 初始值为 1（可用），任务第一次调用 `xSemaphoreTake()` 会成功获取锁，不会阻塞。  
  - **阻塞条件**：只有当互斥锁已被其他任务持有时，后续任务调用 `xSemaphoreTake()` 才会阻塞。

---

### **4. 使用场景示例**
#### **(1) Binary Semaphore**
```c
// 中断服务例程（ISR）中释放信号量
void IRAM_ATTR gpio_isr_handler(void *arg) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xSemaphoreGiveFromISR(binary_sem, &xHigherPriorityTaskWoken);
    if (xHigherPriorityTaskWoken) {
        portYIELD_FROM_ISR();
    }
}

// 任务等待信号量
void task_sync(void *pvParam) {
    while (1) {
        if (xSemaphoreTake(binary_sem, portMAX_DELAY)) {
            // 处理事件...
        }
    }
}
```

#### **(2) Mutex**
```c
SemaphoreHandle_t mutex = xSemaphoreCreateMutex();
int shared_data = 0;

void task_safe_write(void *pvParam) {
    while (1) {
        if (xSemaphoreTake(mutex, portMAX_DELAY)) {
            shared_data++;  // 安全修改共享数据
            xSemaphoreGive(mutex);
        }
        vTaskDelay(10 / portTICK_PERIOD_MS);
    }
}
```

---

### **5. 阻塞问题的根源**
- **Binary Semaphore 初始为空**  
  若未先调用 `xSemaphoreGive()`，直接调用 `xSemaphoreTake()` 会立即阻塞，因为信号量值为 0。

- **Mutex 初始为可用**  
  第一次调用 `xSemaphoreTake()` 总能成功，不会阻塞，后续任务获取时才会因锁被持有而阻塞。

---

### **6. 总结**
| **特性**                | **Binary Semaphore**          | **Mutex**                     |
|-------------------------|-------------------------------|-------------------------------|
| 初始值                  | 0（需手动释放）               | 1（直接可用）                 |
| 所有权                  | 无                            | 严格归属获取者                |
| 优先级继承              | 不支持                        | 支持                          |
| 适用场景                | 任务同步、事件通知            | 共享资源保护                  |
| 阻塞条件                | 初始值为 0 时立即阻塞         | 仅当锁被其他任务持有时阻塞    |

---

### **如何选择？**
- 若需要 **保护共享资源** → 使用 **Mutex**（优先级继承避免反转）。
- 若需要 **任务间同步** → 使用 **Binary Semaphore** 或 **Queue**。


在 FreeRTOS 中，`xSemaphoreTake()` 函数的行为与第二个参数（阻塞时间 `xTicksToWait`）密切相关。以下是详细解释：

---

### **`xSemaphoreTake(task_mutex, 0)` 的具体行为**
1. **立即尝试获取锁**  
   - 如果锁当前可用（未被其他任务占用）：  
     - **立即获取锁**，返回 `pdTRUE`，代码继续执行。
   - 如果锁已被占用：  
     - **立即返回 `pdFALSE`**，不会阻塞等待，代码跳过锁保护的逻辑。

2. **参数 `0` 的含义**  
   - `xTicksToWait = 0` 表示 **不等待**，即非阻塞模式。  
   - 若需等待锁释放，应设置为 `portMAX_DELAY`（无限等待）或具体时间（如 `pdMS_TO_TICKS(100)` 等待 100ms）。

---

### **对比不同阻塞时间的行为**
| **参数值**              | **行为**                                                                 |
|-------------------------|-------------------------------------------------------------------------|
| `xTicksToWait = 0`       | 非阻塞模式：立即返回成功或失败，不等待。                                |
| `xTicksToWait = N`       | 阻塞最多 N 个时钟节拍：若锁在指定时间内未释放，超时返回 `pdFALSE`。     |
| `xTicksToWait = portMAX_DELAY` | 无限阻塞：直到锁被释放或任务被其他事件中断（如信号）。                  |

---

### **你的场景分析**
#### **1. 问题复现**
- **代码逻辑**：  
  ```c
  void button_state_callback(...) {
      if (state == TOUCH_STATE_ACTIVE) {
          if (xSemaphoreTake(task_mutex, 0) == pdTRUE) {  // 非阻塞获取锁
              create_task();  // 创建任务
          }
      }
  }

  void task_function(...) {
      // 执行 10 秒操作
      vTaskDelay(pdMS_TO_TICKS(10000));
      xSemaphoreGive(task_mutex);  // 释放锁
      vTaskDelete(NULL);
  }
  ```
- **现象**：短时间多次触摸会创建多个任务，按顺序执行。

#### **2. 原因**
- **锁未正确限制任务创建**：  
  当第一次触控获取锁并创建任务后，第二次触控时锁已被占用，`xSemaphoreTake` 立即返回 `pdFALSE`，理论上会跳过任务创建。  
  - 若仍观察到多个任务被创建，可能原因：  
    1. **锁未初始化或传递错误**：确保全局锁 `task_mutex` 已通过 `xSemaphoreCreateMutex()` 正确初始化。  
    2. **锁未在任务结束时释放**：检查任务函数是否漏掉 `xSemaphoreGive()`。  
    3. **锁被其他代码意外释放**：确保没有其他地方错误调用 `xSemaphoreGive()`。  
    4. **触控事件队列堆积**：`touch_button_sensor_handle_events` 可能缓存了多次触控事件，回调函数被多次触发。

---

### **验证与修复步骤**
#### **1. 确认锁的初始化**
```c
// 在程序初始化阶段（如 app_main）创建互斥锁
SemaphoreHandle_t task_mutex = NULL;

void app_main() {
    task_mutex = xSemaphoreCreateMutex();  // ✅ 初始化
    // ... 其他初始化代码
}
```

#### **2. 检查锁的释放**
```c
void task_function(void* arg) {
    // 执行操作...
    vTaskDelay(pdMS_TO_TICKS(10000));

    // 确保释放锁
    xSemaphoreGive(task_mutex);  // ✅ 必须释放
    vTaskDelete(NULL);
}
```

#### **3. 添加调试日志**
```c
void button_state_callback(...) {
    if (state == TOUCH_STATE_ACTIVE) {
        if (xSemaphoreTake(task_mutex, 0) == pdTRUE) {
            printf("锁获取成功，创建任务\n");
            create_task();
        } else {
            printf("锁被占用，忽略触控\n");  // 调试输出
        }
    }
}
```

#### **4. 清除触控事件队列**
如果触控事件处理逻辑会缓存多次触发，需在回调中主动清除事件队列：
```c
while (1) {
    touch_button_sensor_handle_events(btn_handle);
    vTaskDelay(pdMS_TO_TICKS(20));
    // 可选：在回调中处理事件后，清空队列
}
```

---

### **总结**
- **`xSemaphoreTake(task_mutex, 0)`** 是非阻塞操作，要么立即成功，要么立即失败。  
- **观察到的任务顺序执行** 表明锁未正确限制任务创建，需检查：  
  1. 锁的初始化与释放。  
  2. 触控事件队列是否堆积。  
  3. 是否有其他代码干扰锁状态。  

通过添加调试日志和验证锁的生命周期，可以快速定位问题根源。