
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

重要参考  
[USB HID 标准文档](https://usb.org/sites/default/files/hut1_6.pdf)  
[HID 描述生成工具](https://www.usb.org/document-library/hid-descriptor-tool)  
[stm32 USB HID多点触摸屏上报安卓触摸信号](https://blog.csdn.net/qq_43332314/article/details/109372862)  
[Touch-Screen 描述参考](./HID%E2%80%90Touch-Screen)  

辅佐参考  
[ESP32S2 实现触摸屏](https://mc.dfrobot.com.cn/thread-312904-1-1.html)  
[安卓对于触控设备的API](https://source.android.google.cn/docs/core/interaction/input/touch-devices?hl=zh-cn#touch-device-driver-requirements)  




