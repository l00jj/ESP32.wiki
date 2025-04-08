

# 实现路径

1. 对 `partitions.csv` 进行修改给定网页文件空间分区
2. 对网页文件进行整体打包写成 `spiffs` 类型的 `.bin` 映像，并设置烧录
3. 实现网络接入
4. 实现基本的 http 网页 restful 服务

# **划分空间**

`partitions.csv` 参考：
```csv
# Name,   Type, SubType, Offset,  Size, Flags
# Note: if you have increased the bootloader size, make sure to update the offsets to avoid overlap
nvs,      data, nvs,     0x9000,  0x6000,
factory,  app,  factory, ,        1M,
webui,    data, spiffs,  ,        2M,
```

## 只读

可以选择对文件进行只读设置
---
待完善
---

# **文件打包**

就是对网页文件的文件夹进行二进制打包，更具体的就是在 `/main/CMakeLists.txt` 进行修改
```
idf_component_register(
  SRCS "main.c"
  INCLUDE_DIRS "."
  PRIV_REQUIRES wifi spiffs
  )

spiffs_create_partition_image(webui ../image_webui/dist FLASH_IN_PROJECT)
```

这里的关键是 `PRIV_REQUIRES` 中必须要有 `spiffs` 才能使用 `spiffs_create_partition_image` 这个指令。  

关于 `spiffs_create_partition_image` 的作用，在于对 `../image_webui/dist` 这个文件夹进行打包，把文件夹打包成 `webui.bin` ，这个可以在 `build` 文件夹中找到，然后修改后续的烧录流程进行修改，会把 `webui.bin` 烧录至 webui 分区中。  


# **HTTP 服务器**

整体上参考 [HTTP 服务器](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-reference/protocols/esp_http_server.html#http)

## 读取空间文件

这里关键是这个指令 `esp_vfs_spiffs_register` 它可以指定在系统中创建一个路径并把这个路径实际指向分区。
```C
  esp_vfs_spiffs_conf_t conf = {
      .base_path = EXAMPLE_WEB_MOUNT_POINT,
      .partition_label = spiffs_partition_name,
      .max_files = 5,
      .format_if_mount_failed = false
  };
  esp_err_t ret = esp_vfs_spiffs_register(&conf);
```

`EXAMPLE_WEB_MOUNT_POINT` 这个就是系统中的路径  
`spiffs_partition_name` 这个是分区的名字

所以这个命令成功挂载就可以在 `open` 命令中去 `EXAMPLE_WEB_MOUNT_POINT` 这个路径下找到具体的文件。