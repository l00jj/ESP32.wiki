
### 正弦曲线
| ease_in_cos | ease_out_sin | ease_in_asin | ease_out_acos |
|---------|---------|---------|---------|
| ![image](https://github.com/user-attachments/assets/18697758-e429-417a-b5e8-d77513048209) | ![image](https://github.com/user-attachments/assets/30f17df9-7f90-4ce0-9021-e33fa3306ea9) | ![image](https://github.com/user-attachments/assets/6a65fbdf-ffaa-4e41-a3ff-183e071ceeb8) | ![image](https://github.com/user-attachments/assets/dd3b9195-3d68-478d-93e5-e9c2c6e60283) |

```C
double ease_in_sin(double t) {
  return cos((t + 2) * M_PI / 2) + 1;
}
double ease_out_sin(double t) {
  return sin(t * M_PI / 2);
}
double ease_in_asin(double t) {
  return asin(t) * 2.0 / M_PI;
}
double ease_out_acos(double t) {
  return acos(1 - t) * 2.0 / M_PI;
}
```

### 指数曲线
| ease_in_cubic | ease_out_cubic | ease_in_cbrt | ease_out_cbrt |
|---------|---------|---------|---------|
| ![image](https://github.com/user-attachments/assets/0df2a335-9b3f-4376-9503-e64915487b4b) |![image](https://github.com/user-attachments/assets/2425a7fe-f98c-4208-9b40-aac7b5d05a58) | ![image](https://github.com/user-attachments/assets/c05349bd-60d1-49a4-83d9-2d6355be779d) | ![image](https://github.com/user-attachments/assets/4ff0e4f6-3724-4454-881d-62c20f07d18f) |

```C
double ease_in_cubic(double t) {
  return t * t * t;
}
double ease_out_cubic(double t) {
  return 1 - pow(1 - t, 3);
}
double ease_in_cbrt(double t) {
  return 1 - cbrt(1 - t);
}
double ease_out_cbrt(double t) {
  return cbrt(t);
}
```

### S曲线
| ease_in_out_sin | ease_out_in_sin | ease_in_out_cubic | ease_out_in_cubic |
|---------|---------|---------|---------|
| ![image](https://github.com/user-attachments/assets/248d64d3-4a7f-42be-b9c0-c021a480b994) | ![image](https://github.com/user-attachments/assets/e2e8429d-ed38-4778-ae11-fc6a3a6c0f00) | ![image](https://github.com/user-attachments/assets/ea843f62-7276-4893-81c3-6de688dd80fb) | ![image](https://github.com/user-attachments/assets/1e23ac0c-9ed9-4c7b-b375-742a0c8726d5) |

```C
double ease_in_out_sin(double t) {
  return (1- cos(M_PI * t)) / 2;
}
double ease_out_in_sin(double t) {
  return acos(1 - 2 * t) / M_PI;
}
double ease_in_out_cubic(double t) {
  return t < 0.5 ? 4.0 * t * t * t : 1.0 - pow(-2.0 * t + 2.0, 3.0) / 2.0;
}
double ease_out_in_cubic(double t) {
  return t < 0.5 ? cbrt(t / 4.0): (2.0 - cbrt(2.0 * (1.0 - t))) / 2.0;
}
```






## 坐标轴转换

把原来基于 `(0,0)` 的狄卡苗坐标系旋转放到 `(startX, startY)` 作为原点，`(endX, endY)` 作为新 X 周正方向的新坐标系上

```javascript
/**
 * 将沿 x 轴的 sin 曲线旋转并平移到目标位置
 * @param {Array} points 原曲线点数组，格式为 [{x: number, y: number}, ...]
 * @param {number} startX 目标起点 x 坐标
 * @param {number} startY 目标起点 y 坐标
 * @param {number} endX 目标终点 x 坐标
 * @param {number} endY 目标终点 y 坐标
 * @returns 变换后的点数组
 */
function transformSinCurve(points, startX, startY, endX, endY) {
    // 计算线段方向角度 θ
    const dx = endX - startX;
    const dy = endY - startY;
    const theta = Math.atan2(dy, dx); // 直接计算反正切，处理所有象限

    // 计算旋转矩阵的 cosθ 和 sinθ
    const cosTheta = Math.cos(theta);
    const sinTheta = Math.sin(theta);

    // 对每个点进行变换
    return points.map(({x, y}) => {
        // 1. 旋转曲线（绕原点）
        const xRot = x * cosTheta - y * sinTheta;
        const yRot = x * sinTheta + y * cosTheta;

        // 2. 平移曲线到目标起点
        const xFinal = xRot + startX;
        const yFinal = yRot + startY;

        return { x: xFinal, y: yFinal };
    });
}
```

---

### 一、**基于幂函数的缓动**
#### 1. **五次方缓动（Quintic Ease）**
   - **特点**：比三次方缓动更强烈的加速和减速效果，适合需要明显“发力”和“收尾”的动画。
   - **公式**：
     ```c
     double ease_in_out_quint(double t) {
         return t < 0.5 ? 16 * t * t * t * t * t : 1 - pow(-2 * t + 2, 5) / 2;
     }
     ```
   - **适用场景**：快速启动、强调动态变化的场景。

#### 2. **二次方缓动（Quadratic Ease）**
   - **特点**：平滑度较低，但计算简单，适合性能敏感的场景。
   - **公式**：
     ```c
     double ease_in_out_quad(double t) {
         return t < 0.5 ? 2 * t * t : 1 - pow(-2 * t + 2, 2) / 2;
     }
     ```
   - **适用场景**：简单动画或移动端优化。

---

### 二、**基于三角函数与指数函数的缓动**
#### 1. **正弦缓动（Sine Ease）**
   - **特点**：通过正弦函数实现平滑的加速减速，过渡更柔和自然。
   - **公式**：
     ```c
     double ease_in_out_sine(double t) {
         return -(cos(M_PI * t) - 1) / 2;
     }
     ```
   - **适用场景**：UI元素过渡、自然运动（如滚动效果）。

#### 2. **指数缓动（Exponential Ease）**
   - **特点**：在动画开始或结束时产生突然的变化，中间段平缓。
   - **公式**（以EaseInOut为例）：
     ```c
     double ease_in_out_expo(double t) {
         return t == 0 || t == 1 ? t : 
                t < 0.5 ? pow(2, 20 * t - 10) / 2 : 
                (2 - pow(2, -20 * t + 10)) / 2;
     }
     ```
   - **适用场景**：模拟物理开关、强调突然变化。

---

### 三、**物理模拟类缓动**
#### 1. **弹性缓动（Elastic Ease）**
   - **特点**：模拟弹簧振动效果，在终点附近产生多次回弹。
   - **公式**（简化的弹性效果）：
     ```c
     double ease_in_out_elastic(double t) {
         const double c = 2 * M_PI / 3;
         return t == 0 || t == 1 ? t :
                t < 0.5 ? -(pow(2, 10 * (2 * t - 1)) * sin((20 * t - 11.125) * c)) / 2 :
                pow(2, -10 * (2 * t - 1)) * sin((20 * t - 11.125) * c) / 2 + 1;
     }
     ```
   - **适用场景**：弹跳按钮、趣味性交互。

#### 2. **圆形缓动（Circular Ease）**
   - **特点**：基于圆形曲线，加速和减速阶段更接近匀速。
   - **公式**：
     ```c
     double ease_in_out_circ(double t) {
         return t < 0.5 ? 
                (1 - sqrt(1 - pow(2 * t, 2))) / 2 :
                (sqrt(1 - pow(-2 * t + 2, 2)) + 1) / 2;
     }
     ```
   - **适用场景**：机械运动模拟（如进度条）。

---

### 四、**自定义贝塞尔曲线缓动**
#### 1. **三次贝塞尔曲线**
   - **特点**：通过控制点灵活调整缓动曲线，支持复杂动画路径。
   - **示例**（CSS中常用的 `cubic-bezier(0.645, 0.045, 0.355, 1)`）：
     ```c
     // 需实现贝塞尔曲线插值计算，或调用现有库函数。
     ```
   - **适用场景**：高度定制化的动画需求（如设计系统）。

#### 2. **自定义幂函数**
   - **特点**：通过调整幂次（如七次方）控制缓动强度。
   - **公式**（参考Silverlight自定义缓动）：
     ```c
     double ease_in_out_custom(double t, int power) {
         return t < 0.5 ? 
                pow(2 * t, power) / 2 : 
                (2 - pow(2 * (1 - t), power)) / 2;
     }
     ```
   - **适用场景**：实验性动画或特殊效果。

---

### 五、**选择建议**
1. **自然平滑**：优先选择**正弦缓动**或**贝塞尔曲线**，过渡更柔和。
2. **强调动态**：使用**五次方缓动**或**弹性缓动**，增强视觉冲击力。
3. **性能优化**：采用**二次方缓动**或预计算的查表法（LUT）。

---

### 六、**可视化工具推荐**
- **在线调试**：使用 [Cubic Bezier Editor](https://cubic-bezier.com/) 或 [Easing Functions Cheat Sheet](https://easings.net/) 对比不同函数曲线。
- **代码库参考**：  
  - [jQuery Easing Plugin](http://gsgd.co.uk/sandbox/jquery/easing/)（支持多种预设）  
  - [Dotween Ease Functions](https://dotween.demigiant.com/documentation.php)（Unity插件）。

通过结合具体场景和性能需求，选择或组合上述方案，可实现更自然的动画效果。