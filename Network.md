# AP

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