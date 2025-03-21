# 环境搭建

最简单就是按照官方文档一步步搭建  
https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/get-started/index.html  

实际就是安装 `ESP-IDF` `CMake` `Ninja` `python`，但实际有更简单的办法：
1. 安装 vscode  
2. 安装 [ESP-IDF 插件](https://github.com/espressif/vscode-esp-idf-extension/blob/master/README_CN.md)
3. 在插件里面直接一键配置即可

实际里面 espressif 和 esp-idf 文件夹里面就包含了全部需要的配件，插件目录里面就有配置，所以不需要按照官方说明去一个个软件下载，除非需要对整个系统进行默认值修改，那么单独安装更为合适，一个需要大概 10G 空间，`espressif` 建议不要选隐藏文件名，不好维护。

先定义好文件夹，`python` 先乱填，后面等下载好了再找里面的 python 路径填入即可，如果实在没有再也可以按照官方指导找一个对应的版本，不要太高也不要低于官方建议，有些组件不支持高版本，python 各个版本会对组件名字更新或者干脆移除或者合并了，有些高版本对不上低版本的情况，编译或者调试会报错。

<img width="1392" alt="image" src="https://github.com/user-attachments/assets/83286bb4-f692-4d60-a0df-98153517b1a9" />


# vscode 设置

## 关于 c/c++ 格式化
[参考](https://blog.csdn.net/Tony_StarkX/article/details/141894277)  
可以选用 `vcFormat`，然后修改 `{` 的位置让整体更紧凑

# 添加组件

[在vscode的ESP-IDF中使用自定义组件](https://blog.csdn.net/cnnews/article/details/144693471)  
