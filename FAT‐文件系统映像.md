# 本地文件夹转片上空间

把本地的文件夹生成映像文件录入 Flash 主要参考用例 
[fatfsgen](https://github.com/espressif/esp-idf/tree/5c51472e82a58098dda8d40a1c4f250c374fc900/examples/storage/fatfs/fatfsgen)  

核心代码是 `main/CMakeLists.txt` 中的生成与设置是否可写入
```txt
set(image ../fatfs_image)

if(CONFIG_EXAMPLE_FATFS_MODE_READ_ONLY)
    fatfs_create_rawflash_image(storage ${image} FLASH_IN_PROJECT PRESERVE_TIME)
else()
    fatfs_create_spiflash_image(storage ${image} FLASH_IN_PROJECT PRESERVE_TIME)
endif()
```