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