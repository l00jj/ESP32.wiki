# 20 个字限制

正常不会有这个需求，但如果你要设置设备接入 WIFI 或者显示文字，那很可能超过 20 字符，这时基本就是抓瞎，核心需要了解蓝牙的接收方法和分包 MTU。

以下经验为 esp32c3 的固件 `[v1.24.0 (2024-10-25) .bin]`，API 文档 v1.24.0。

!!!
必须提醒，测试这个问题必须先判断测试用的 APP 或者小程序发出出来的信息确实就是超过 20 个字符，不然测试会浪费不必要的精力，先确保发送端没有问题
!!!

## 高端操作 - 修改固件

https://github.com/micropython/micropython/issues/6947

这位老哥不知道是因为 MTU 设置不对还是怎么样，最后选择直接逆向固件改里面的 `MP_BLUETOOTH_DEFAULT_ATTR_LEN` 接收池的大小并成功，这个看自己水平了，而且并不适用全部情况，每次都得改。

## 错误操作 - 设置 rxbuf

```python
ble.config(rxbuf=256) # 核心代码
```
虽然文档内有提及这个参数，但实际他们固件中已经移出这个操作，这里是他们移出的原因
https://github.com/orgs/micropython/discussions/11865

但不能设置这个参数，因为设置会报错

## 无效操作 - 设置 ble.gatts_write

有些教程会让你设置这个
```python
ble.gatts_write(write_handle, bytes(1024))
```
连文档中也这样说明 https://docs.micropython.org/en/v1.24.0/library/bluetooth.html#gatt-server
也是提示默认只能接收 20 个字节，如果需要加大，需要设置这个参数。

但实际也是无效，个人猜测是因为 esp32 系列的固件都是默认 20 个字节，可能高端型号硬件上可以调节，但 esp32c3 来说，这个是无效的，而且就算有效，也不是解决的办法，因为它设置的是本地的字节大小。

## 无效操作 - 设置 ble.gatts_set_buffer

例如这里的大神教的就是设置这个，https://www.zhihu.com/zvideo/1532694323103154176?utm_id=0
```python
ble.gatts_set_buffer(write_handle, 40, False)
```

文档实际也写的很含糊 https://docs.micropython.org/en/v1.24.0/library/bluetooth.html#bluetooth.BLE.gatts_set_buffer

我个人的理解，高端的型号如 esp32s3 应该是有用的，他这个设置确实可以修改接收信息的信息池大小，但这个只是修改缓存区的大小，可以理解为，这个设置只设置了厂库的大小，但货的大小没有设置，所以如果货本身就 40 字节的，那么把仓库加大当然可以接收完整，但对于低端型号如 esp32c3，文档也写了，就是 20 字节的，所以调整这个可以发现，设置 40 是无效的，但设置 10 确有效，会切断原本 20 字节的信息，所以这个操作是有用的，只是对这个问题无效。

## 有效的方案 - MTU

其关键词就是 ble MTU，这个方向搜索可以有发现。
其实真正有效的方案文档就写了，但是很含糊总有两处
- 设置 MTU 大小：[ble.config(mtu=512)](https://docs.micropython.org/en/v1.24.0/library/bluetooth.html#bluetooth.BLE.config)
- 处理 MTU ：[ble.gattc_exchange_mtu(conn_handle)](https://docs.micropython.org/en/v1.24.0/library/bluetooth.html#bluetooth.BLE.gattc_exchange_mtu)
- 设置本地接收信息缓存大小：[ble.gatts_set_buffer(write_handle, 512, False)](https://docs.micropython.org/en/v1.24.0/library/bluetooth.html#bluetooth.BLE.gatts_set_buffer)

但具体到如何写这个代码和具体原理，没有说明，个人理解是，无论是发送方还是接收方，默认就是 20 字节的单次收发，但在对接连接时，两个设备会商量一个分包传输的规则，这个规则的确定不需要我们写，固件和硬件层面已经做了。但由于各个蓝牙版本和设备的原因，这个并不 100% 有效，也就是未必能商量出一个有效的方法，所以这个方案也未必已经有效，如果有效，那么当发送方需要发送超过 20 字节，会通知接收方走 MTU，这时就需要有 MTU 的缓存池，和处理 MTU 协商的接口，所以需要上面两个步骤都进行。

整个环节：
1. 设置 MTU 商定时的大小；
2. 设备接入时，商定 MTU；
3. 正常接收信息，但超过 20 字符走 MTU；
4. 完成后也是正常触发 event == 3 IRQ_GATTS_WRITE 修改事件

```python
import bluetooth
import ujson

# 初始化蓝牙
ble = bluetooth.BLE()
ble.active(True)

# 定义蓝牙服务 UUID
UART_SERVICE_UUID = bluetooth.UUID("6E400001-B5A3-F393-E0A9-E50E24DCCA9E")
TX_CHAR_UUID = bluetooth.UUID("6E400003-B5A3-F393-E0A9-E50E24DCCA9E")
RX_CHAR_UUID = bluetooth.UUID("6E400002-B5A3-F393-E0A9-E50E24DCCA9E")

# 定义特征
uart_service = (
    UART_SERVICE_UUID,
    (TX_CHAR_UUID, bluetooth.FLAG_READ | bluetooth.FLAG_NOTIFY),
    (RX_CHAR_UUID, bluetooth.FLAG_WRITE),
)

# 注册服务
((tx, rx), ) = ble.gatts_register_services((uart_service, ))


ble.config(mtu=100) # 核心代码
ble.gatts_set_buffer(write_handle, 40, False) # 可能需要修改本地缓存池的大小 40 就是在字符长度限制

# 商量 MTU
def negotiate_mtu(conn_handle):
    # ble.gattc_exchange_mtu(rx, bytes(100)) # 旧版本的 API，不要用，当前把大小设置分离到 config 了
    try:
        self.ble.gattc_exchange_mtu(conn_handle) # 核心代码
    except Exception as e:
        print("Failed to set MTU:", e)

# 回调函数
def on_ble_irq(event, data):
    if event == 1: # IRQ_CENTRAL_CONNECT 对接事件
        conn_handle, _, _ = data
        negotiate_mtu(conn_handle) # 对接入的设备进行 MTU 商定
        
    elif event == 2: # IRQ_CENTRAL_DISCONNECT 断链事件
        conn_handle, _, _ = data
        print("Central disconnected, handle:", conn_handle)
    elif event == 3: # IRQ_GATTS_WRITE 修改事件（接收信息主要渠道）
        conn_handle, value_handle = data
        if value_handle == rx:
            data = ble.gatts_read(rx)
            # on_rx(data) # 这里 data 已经是最终数据了，怎么处理就是具体业务函数了，如果是文本 data.decode('utf-8') 转义一下就行了
            print("msg", data)
    elif event == 21: #IRQ_MTU_EXCHANGED 发送 MTU 事件
        conn_handle, new_mtu = data
        print("MTU exchanged, new MTU:", new_mtu)

# 设置回调函数
ble.irq(on_ble_irq)
```

对于里面可能出现的各种蓝牙事件，文档中描述是 https://docs.micropython.org/en/v1.24.0/library/bluetooth.html#bluetooth.BLE.irq
里面有完整的列表。

如果设置成功，也就是 `ble.config(mtu=100)` 和 `ble.gattc_exchange_mtu(rx)` 都生效了，那么在 `event == 3` 之前会出现 `event == 21` 事件，这个事件不处理也可以，因为不需要我们手动去合包和解包。

如果以上都不行，那么可能发送方不支持 MTU 或者商量失败，或者当前固件版本和API发生了变动。