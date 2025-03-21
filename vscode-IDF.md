# 添加组件

[入门 ESP-IDF 工程结构](https://www.bilibili.com/video/BV18keGeaEhE/)  

## 添加自定义组件
[在vscode的ESP-IDF中使用自定义组件](https://blog.csdn.net/cnnews/article/details/144693471)  

要点是在 IDF 的插件中找到添加组件，点击命名即可。
如果自定义组件中需要引入 esp 的官方或者自带组件，需要在 CMakeLists.txt 里面修改请求如需要 `esp_tinyusb`，可以这么写：
```
// components/mycomponent/CMakeLists.txt

idf_component_register(
  SRCS "mycomponent.c"
  REQUIRES esp_tinyusb
  INCLUDE_DIRS "include")
```
