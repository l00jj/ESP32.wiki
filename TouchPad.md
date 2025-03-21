# 触控设计指南
[触控设计指南](https://github.com/espressif/esp-iot-solution/blob/release/v1.0/documents/touch_pad_solution/touch_sensor_design_cn.md)  
> 添加电阻降低感染，建议 510Ω。
> 触控面积尽量大。如走线处于下层过孔到上层的触控区，那么触控区下方不要铺铜。


# 触摸按键传感器
[触摸按键传感器 - touch_button_sensor](https://docs.espressif.com/projects/esp-iot-solution/zh_CN/latest/touch/touch_button_sensor.html)  

直接照搬文档的入门示例说明即可。

# 触摸接近感应传感器
[触摸接近感应传感器 - touch_proximity_sensor](https://docs.espressif.com/projects/esp-iot-solution/zh_CN/latest/touch/touch_proximity_sensor.html#id1)  
[touch_proximity_sensor 用例参考](https://github.com/espressif/esp-iot-solution/blob/master/examples/touch/touch_proximity/main/touch_proximity_main.c)  

touch_proximity_sensor 实现时核心在于配置设置表，最低启动参数
``` C
config.channel_num = 1; // 通道数量
config.channel_list[0] = TOUCH_PAD_NUM3; // 通道对应的IO
config.threshold_p[0] = 0.002; // 通道对应的触发参数
config.threshold_n[0] = 0.002; // 通道对应的触发参数
```