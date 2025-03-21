
# Mac 环境下使用 WireShark 抓包 USB
[参考](https://blog.csdn.net/anjisi/article/details/118651906)  

1. 安装 [WireShark](https://www.wireshark.org/)；
2. 终端 `csrutil status`，如 `System Integrity Protection status: enabled.`，则需要关闭；
3. 关闭 SIP，[参考](https://www.jianshu.com/p/fe78d2036192)；
3.1. 重启 `cmd+r` 进入 Recovery 模式。实用工具中打开终端，输入：`csrutil disable`，重启；
4. 开启 USB 监控 `sudo ifconfig XHC20 up`，如 SPI 未关，会提示找不到这个端口；


# HID 报文

## 要点
反馈的报文必须根据描述的内容反馈，不能报少也不能报多。所以需要注意每个描述的长度。  
报文ID必须要与描述的一一对应，描述如果没有设定ID，就是默认 0，报文同理，但不能说没有就是可以随意。  

# HID - Touch Screen 

## 参考

标准文档  
[USB HID 标准文档](https://usb.org/sites/default/files/hut1_6.pdf)  
[HID 描述生成工具](https://www.usb.org/document-library/hid-descriptor-tool)  
[Touch-Screen 描述参考](./HID%E2%80%90Touch-Screen)  

代码参考  
[触控笔参考描述](https://android.googlesource.com/kernel/msm/+/refs/heads/android-msm-bullhead-3.10-marshmallow-mr1-eas/drivers/hid/hid-uclogic.c)  
[stm32 USB HID多点触摸屏上报安卓触摸信号](https://blog.csdn.net/qq_43332314/article/details/109372862)  
[ESP32S2 实现触摸屏](https://mc.dfrobot.com.cn/thread-312904-1-1.html)  
[安卓对于触控设备的API](https://source.android.google.cn/docs/core/interaction/input/touch-devices?hl=zh-cn#touch-device-driver-requirements)  

## 代码细节

在空 ESP-IDF 项目中引入 `tinny-usb` 后，需要更改 `sdkconfig` 中的 `Human Interface Device Class (HID)` `TinyUSB HID interfaces count` 至少为 `1`，默认是 `0`，会因无入口报错。  
<img width="359" alt="image" src="https://github.com/user-attachments/assets/8e141821-3bc3-4c5c-b737-2f83d6184992" />



## 解析事项

### Unit_Exponent
属性代号是 `0x55`，用于把输入的数值进行比率缩放，而且它的属性值是一个直接的数值取补反，例如 `0x55, 0x0D`，其 `0x0D` 对应整数值是 `13`，但其实际需要取反，也就是实际代表 `0x0D == -3`。所以实际指代 $10^{-3} = 0.001$，也就是输入的数据最后会 **乘以 0.001**。

### Unit
属性代号 `0x65`，其值：  
无单位：`0x00`  
厘米 (cm)：`0x11`（线性SI单位）  
英寸 (in)：`0x33`（线性英制单位）  

### Logical_Minimum
描述中每个属性名都是对应一个特定的功能，例如 `0x15` 与 `0x16` 虽然都是指 `Logical_Minimum` 这个属性，但前者取值范围是一个字节即可以用范围是 `0 ~ 255`，后者就是两个字节即可用范围是 `0 ~ 65535`。



