√ 选长脚母排（深圳市骏兴电子商城）
> 直接购买长脚更为容易实现

√ 测试红外接口能否使用RX-GPIO20
> 测试可行

√ 测试温控接口能否只使用TX-GPIO21，电源接地
> 可以接 TX-GPIO21，但长接电源更稳定，故不采用寄生电源

√ 丝印断连
> 太窄，无法断开

√ 完成PCB

√ esp32c3的USB串口问题ch340c是否必要  
> ch340c更多用于批量下载（规模生产），可以不用

√ esp32c3选型（淘宝）  
> ICGO，esp32c3-C3FH4，￥6.5

x esp32c3是否必须震晶  
> 非模组需要


https://item.taobao.com/item.htm?id=811410332727
E101-S3WN8-PS
8.65


## 飞线问题

https://www.bilibili.com/video/BV1At421h7Ui
12:31

## LED 指示灯设计

https://www.bilibili.com/video/BV1DbxueNECv/
<img width="647" alt="image" src="https://github.com/user-attachments/assets/61e87a74-9df1-4830-a26a-b2f5f185b109">

https://www.bilibili.com/video/BV1DP411V7HL
恒流芯片


## 散热孔设计问题

https://www.bilibili.com/video/BV1og4y1k7s1
多参照厂家，分孔，锡膏分块，不要涂太多

## 异形板

https://www.douyin.com/video/7212933700386934027

## 其他驱动芯片

开关
NLU200x
NPN型开关
https://www.ti.com/cn/lit/ds/symlink/uln2003a.pdf

H桥

https://www.ti.com/cn/lit/ds/symlink/drv8872.pdf?ts=1732583613397

## DRV8313 驱动芯片

原文：https://www.cnblogs.com/ningmeng484/p/12056935.html

拿到这个电路之后，有些关键的电路该图也已经给出，其内部包含了三个半桥驱动电路，半桥里面有一个OCP，它是什么意思呢？它是指自动输入补偿的过流保护电路(我也是百度的)，说白了就是防止过流用的。一个桥臂由两个MOS管组成，上桥臂接VM(VM是12V)，下桥臂接地(注意：这里一定要接地)，重点是左边这个小白框(上面标记Predriver)里面的电路，可惜，该图并没有将它绘制出来。这块逻辑电路的上边有一个Charge Pump，这个叫做电荷泵，类似于一个微型变压器，用来调压用的(主要是降压)，紧接着看左边电路，有一个箭头指向这个方框，上面标记VM，然后一个箭头指出去，上面标记V3P3OUT，这是什么意思呢？其实也可以把这块电路理解成一个降压器，VM(12V)电压输入，输出3.3V电压。没错，芯片自带3.3V电压输出，也就是说这款芯片只需要一个12V的直流电源输出即可，它自身可以输出3.3V电压，无需外界在输入电压。那么这个3.3V电压是做什么用的呢？我们接着往下看，下面有一个很长的长方形，这是低压端(单片机所控制的)的控制逻辑电路，有三个低压信号输入端子，三个信号使能端子(高电平使能输入，即该引脚为高电平时，对应的输入端有效)，下面有一个RESET和SLEEP端子，分别是TI设计的重置和休眠引脚端口。低电平进入休眠模式，低电平复位输入，即要使芯片正常工作，必须使这两个引脚处于高电平状态，这样我们就回答了上面那个问题。3.3V电压输出可以接到这些引脚上，从而让芯片能够正常工作。

![image](https://github.com/user-attachments/assets/51bacdfb-1c42-43a5-8598-9d33b3cc2caa)
