# AP

## 如何添加密码
如加入密码需要设置安全策略
https://github.com/micropython/micropython/issues/8407
```python
ap = network.WLAN(network.AP_IF)
ap.active(True)
ap.config(essid='networkName', password='strongPassword', authmode=network.AUTH_WPA_WPA2_PSK)

while ap.active() == False:
    pass
print('Connection successful')
print(ap.ifconfig())
```

## 切换报错

在 wifi 和 ap 来回切换时，如果激活和设置前后相反，可能会导致报错`Wifi Invalid Mode`。
所以建议是先激活再设置。
```
ap.active(True)
ap.config(essid="essid", password="password", authmode=network.AUTH_WPA_WPA2_PSK)
```

## 硬件报错

来回切换模式，在 AP 模式下软重启，很可能导致报错，且只能硬重启：
```
PROBLEM IN THONNY'S BACK-END: mainloop error (thonny.plugins.micropython.mp_back.ProtocolError: Could not get raw-paste confirmation).
See Thonny's backend.log for more info.
You may need to press "Stop/Restart" or hard-reset your MicroPython device and try again.


Process ended with exit code 17.
```