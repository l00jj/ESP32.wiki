# IDF
[常用指令](https://blog.51cto.com/zyxfighting/11715800)  

# 触控功能

[触控设计指南](https://github.com/espressif/esp-iot-solution/blob/release/v1.0/documents/touch_pad_solution/touch_sensor_design_cn.md)  
> 添加电阻降低感染，建议 510Ω。
> 触控面积尽量大。如走线处于下层过孔到上层的触控区，那么触控区下方不要铺铜。

[touch_proximity_sensor 说明](https://docs.espressif.com/projects/esp-iot-solution/zh_CN/latest/touch/touch_proximity_sensor.html)  
[touch_proximity_sensor 用例参考](https://github.com/espressif/esp-iot-solution/blob/master/examples/touch/touch_proximity/main/touch_proximity_main.c)  

touch_proximity_sensor 实现时核心在于配置设置表，最低启动参数
``` C
config.channel_num = 1; // 通道数量
config.channel_list[0] = TOUCH_PAD_NUM3; // 通道对应的IO
config.threshold_p[0] = 0.002; // 通道对应的触发参数
config.threshold_n[0] = 0.002; // 通道对应的触发参数
```

# RGBLED
[led_strip](https://components.espressif.com/components/espressif/led_strip/versions/3.0.0?language=en)  
可以直接用esp的官方用例 blink 作为参考


# 关于 JTAG 与 OTG

参考 [ESP32-S3 通过USB Serial更新固件](https://www.cnblogs.com/wanglouxiaozi/p/17987323) 

根据文章与手册，ESP32S3 的 IO19、IO20，对应内部一个USB接收器，接收器有两条通路，一条到 JTAG，一条到 OTG，至于选择把数据传输到哪个。
> eFuse 中的 EFUSE_USB_PHY_SEL 位决定内部收发器与哪个外设相连。若该位为 0，内部收发器与 USB 串行/JTAG 外设相连；若该位为 1，内部收发器与 USB OTG 外设相连。当 RTC_CNTL_SW_HW_USB_PHY_SEL_CFG 为 1 时，由 RTC_CNTL_SW_USB_PHY_SEL_CFG控制内部收发器与哪个外设相连（与 EFUSE_USB_PHY_SEL 位的使用方式相同）。 


# 查询当前可用端口
非windows可以用 `ls /dev/tty*` 获取，更简单的方法可以vscode中选择端口，然后弹出的提示框展开复制。

# 检查 efuse 状态
命令 `espefuse.py --port YOUR_PORT summary`
[JTAG不可逆取消](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-guides/jtag-debugging/configure-other-jtag.html)  
