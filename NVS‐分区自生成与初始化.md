# 为什么需要 NVS 分区自动化初始

NVS 是一个键值存放区，正常是需要在业务代码中初始化与键值存放，那么如果不希望在代码中进行键值的初始化，例如某些值wifi账号密码又或者参数的初始值，都希望最好是 NVS 分区中本来就有，这样就不需要每次都初始化。

那么就需要把一些数据直接制作成 NVS 的 `.bin` 文件烧录是直接烧录，这样就不需要在流程代码中进行初始化，例如的说明在
[NVS 分区生成程序](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-reference/storage/nvs_partition_gen.html#nvs-namespace)  

在上面基础上进行一定的自动化外围搭建，就可以在正常编译主体 `app.bin` 的时候一并自动处理这个环节。

# NVS 分区自动化

可以通过 **定制 ESP-IDF 的构建流程** 实现 CSV 到 BIN 的自动转换和烧录集成。以下是完整的配置方案，只需维护 `nvs_init.csv` 即可实现全自动化流程：


## **1. 项目结构配置**
```bash
your_project/
├── components/
├── main/
├── partitions.csv
├── CMakeLists.txt
├── project_include.cmake     # 新增自定义构建功能
└── nvs_init                  # 新增 NVS 构建目录
    └── nvs_init.csv
```


## **2. 自定义 CMake 构建功能**

这个自动生成 `nvs.bin` 并且指定烧录的功能并不直接包含在默认的组件中，所以需要自己写完整的生成和烧录流程，但官方给出了示例  
[esp-idf/components/nvs_flash/project_include.cmake](https://github.com/espressif/esp-idf/blob/5c51472e82a58098dda8d40a1c4f250c374fc900/components/nvs_flash/project_include.cmake#L2)  

```cmake
# nvs_create_partition_image
#
# Create a NVS image of the specified CSV on the host during build and
# optionally have the created image flashed using `idf.py flash`
function(nvs_create_partition_image partition csv)
    set(options FLASH_IN_PROJECT)
    set(one VERSION)
    set(multi DEPENDS)
    cmake_parse_arguments(arg "${options}" "${one}" "${multi}" "${ARGN}")

    # Default to version 2
    if(NOT DEFINED arg_VERSION)
        set(arg_VERSION 2)
    endif()

    idf_build_get_property(idf_path IDF_PATH)
    set(nvs_partition_gen_py
        ${PYTHON}
        ${idf_path}/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py
       )

    get_filename_component(csv_full_path ${csv} ABSOLUTE)

    partition_table_get_partition_info(size "--partition-name ${partition}" "size")
    partition_table_get_partition_info(offset "--partition-name ${partition}" "offset")

    if("${size}" AND "${offset}")
        set(image_file ${CMAKE_BINARY_DIR}/${partition}.bin)

        add_custom_command(
            OUTPUT ${image_file}
            COMMAND ${nvs_partition_gen_py} generate --version ${arg_VERSION} ${csv_full_path} ${image_file} ${size}
            MAIN_DEPENDENCY ${csv_full_path}
            DEPENDS ${arg_DEPENDS}
            COMMENT "Generating NVS partition image for ${partition} from ${csv}"
           )

        add_custom_target(nvs_${partition}_bin ALL DEPENDS ${image_file})

        set_property(
            DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
            APPEND
            PROPERTY ADDITIONAL_CLEAN_FILES ${image_file}
           )

        idf_component_get_property(main_args esptool_py FLASH_ARGS)
        idf_component_get_property(sub_args esptool_py FLASH_SUB_ARGS)
        esptool_py_flash_target(${partition}-flash "${main_args}" "${sub_args}" ALWAYS_PLAINTEXT)
        esptool_py_flash_to_partition(${partition}-flash "${partition}" "${image_file}")

        add_dependencies(${partition}-flash nvs_${partition}_bin)

        if(arg_FLASH_IN_PROJECT)
            esptool_py_flash_to_partition(flash "${partition}" "${image_file}")
            add_dependencies(flash nvs_${partition}_bin)
            add_dependencies(encrypted-flash nvs_${partition}_bin)
        endif()
    else()
        set(message
            "Failed to create NVS image for partition '${partition}'. "
            "Check project configuration if using the correct partition table file."
           )
        fail_at_build_time(nvs_${partition}_bin "${message}")
    endif()
endfunction()
```

把这个 `project_include.cmake` 的代码直接拷贝并保证在根目录即可，`project_include.cmake` 是一个会自动加载的文件，所以不需要再进行额外的添加词条。
具体解释 [project-include-cmake](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-guides/build-system.html#project-include-cmake)  

> 如果需要自己手动生成 `nvs.bin` 文件参考 [NVS 分区生成程序](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-guides/build-system.html#project-include-cmake) 具体指令 `python nvs_init/nvs_partition_gen.py generate nvs_init/nvs_init.csv nvs_init/nvs_partition.bin 0x9000` 其中 `nvs_partition_gen.py` 是文档第一行说的地址中拷贝 [nvs_flash/nvs_partition_generator/nvs_partition_gen.py](https://github.com/espressif/esp-idf/blob/5c51472e/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py)


## **3. 添加 CMake 构建规则**
在项目根目录的 `CMakeLists.txt` 末尾添加：
```cmake
# ... 原代码

+ 新增以下代码
# 包含自定义构建规则
nvs_create_partition_image(nvs ./nvs_init/nvs_init.csv FLASH_IN_PROJECT)
```

---

## **4. 创建 NVS 结构表**

具体参考 [CSV 文件格式](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-reference/storage/nvs_partition_gen.html#csv)

```csv
key,type,encoding,value
config,namespace,,
a_wifi_ssid,data,string,MyDefaultSSID
a_wifi_pass,data,string,MySecurePassword
```

### 复合 NVS 结构

对于复合结构体的内容，需要将其转为 `,data,hex2bin,` 形式，假如实体为
```
typedef struct {
    char ssid[32];
    char password[64];
} wifi_config_t;

wifi_config_t cfg = {
    .ssid = "MyDefaultSSID",          // 32字节（实际长度13，剩余19字节填充0）
    .password = "MySecurePasswordfdsfsfs" // 64字节（实际长度20，剩余44字节填充0）
};
```

将 ssid 与 password 转换为 HEX，转换过程

```python
# ASCII: M y D e f a u l t S S I D \0 → 共32字节
# HEX -> 4D 79 44 65 66 61 75 6C 74 53 53 49 44 00 [后续19个00填充]
# ASCII: M y S e c u r e P a s s w o r d f d s f s f s \0 → 共64字节
# HEX -> 79 53 65 63 75 72 65 50 61 73 73 77 6F 72 64 66 64 73 66 73 66 73 00 [后续44个00填充]

import binascii

class WifiConfig:
    def __init__(self):
        self.ssid = "MyDefaultSSID".ljust(32, '\x00')  # 32字节定长
        self.password = "MySecurePasswordfdsfsfs".ljust(64, '\x00')  # 64字节定长

    def to_hex(self):
        data = self.ssid.encode() + self.password.encode()
        return binascii.hexlify(data).decode().upper()

if __name__ == "__main__":
    cfg = WifiConfig()
    print(cfg.to_hex())
```

所以最后就是
```csv
key,type,encoding,value
config,namespace,,
wifi_config,data,hex2bin,4D7944656661756C7453534944000000000000000000000000000000000000004D7953656375726550617373776F72646664736673667300000000000000000000000000000000000000000000000000000000000000000000
```
测试读取
```C
    nvs_handle_t testhandle;
    ESP_ERROR_CHECK(nvs_open("config", NVS_READONLY, &testhandle)); // 匹配 CSV 中的命名空间

    // 读取 BLOB
    wifi_config_tt wifi_config_cccc;
    size_t len = sizeof(wifi_config_cccc);
    ESP_ERROR_CHECK(nvs_get_blob(testhandle, "wifi_config", &wifi_config_cccc, &len));
    /* 试探读取
    size_t required_size = 0;
    if (nvs_get_blob(handle, "wifi_cfg", NULL, &required_size) == ESP_OK) {
        nvs_get_blob(handle, "wifi_cfg", &wifi_config, &required_size);
    }
    */
    
    ESP_LOGE(TAG, "----------->SSID: %s", wifi_config_cccc.ssid);      // 输出 MyDefaultSSID
    ESP_LOGE(TAG, "----------->Password: %s", wifi_config_cccc.password); // 输出 MySecurePasswordfdsfsfs
    nvs_close(testhandle);
```

## 读写例程

https://github.com/espressif/esp-idf/blob/38628f98b9000ded87827dccbd8a5a1827392cfb/examples/storage/nvs/nvs_rw_value/main/nvs_value_example_main.c