# 关于 JTAG 与 OTG

参考 [ESP32-S3 通过USB Serial更新固件](https://www.cnblogs.com/wanglouxiaozi/p/17987323) 

根据文章与手册，ESP32S3 的 IO19、IO20，对应内部一个USB接收器，接收器有两条通路，一条到 JTAG，一条到 OTG，至于选择把数据传输到哪个。
> eFuse 中的 EFUSE_USB_PHY_SEL 位决定内部收发器与哪个外设相连。若该位为 0，内部收发器与 USB 串行/JTAG 外设相连；若该位为 1，内部收发器与 USB OTG 外设相连。当 RTC_CNTL_SW_HW_USB_PHY_SEL_CFG 为 1 时，由 RTC_CNTL_SW_USB_PHY_SEL_CFG控制内部收发器与哪个外设相连（与 EFUSE_USB_PHY_SEL 位的使用方式相同）。 


