# hal_espressif (omni-embedded local HAL)

ESP-IDF 硬件抽象层（HAL）的精选只读子集，供 **omni-embedded M23** 的 ESP32-S3 支持使用。
本仓库先在本地用 git 管理；**尚未配置远端**，由用户后续推送到 GitHub，再把本目录注册为
`omni-embedded` 的只读 git 子模块（`modules/hal_espressif`）。

## 上游来源

- Upstream: <https://github.com/espressif/esp-idf>
- Tag: **v6.1.1**（2026-11-16 release）
- Commit: `051e4c4eb20346e043cdd47bc388fde75ff8af63`（2026-11-13）
- License: Apache-2.0（见 `LICENSE`）

本仓库内容从 `D:\esp\v6.1.1\esp-idf\components` 复制，只做**选取/裁剪**，没有修改源码：

- 组件以 `components/<idf-component>/...` 保存，路径与 ESP-IDF 相同。
- `components/soc` 只保留 `esp32s3/`、`include/` 与顶层文件（其他芯片目录未纳入）。
- 未复制测试/文档目录（`test_apps/`、`tests/`、`test/`、`docs/`）与嵌套 `.git`。
- 首版尚未纳入的连接/OS/协议栈组件：BT、Wi-Fi、PHY/coex、mbedTLS、wpa_supplicant、
  lwIP、OpenThread、IEEE 802.15.4、FreeRTOS、esptool_py、NVS/FATFS 等；omni 使用自己的 OS、
  Kconfig/构建系统与驱动模型，按 M23 后续阶段再评估是否从 IDF v6.1.1 引入对应组件。
- 当前清单（`components/` 下实际存在）：见 `components/` 目录；共 **98 个 IDF 组件**，
  包括 soc/hal/esp_rom/esp_common/esp_hw_support/esp_system/xtensa/esp_libc/heap/log/
  spi_flash/efuse/esp_timer/esp_mm/esp_psram/esp_lcd/sdmmc 及全部 `esp_hal_*`、`esp_driver_*` 等。

## omni 接入（`omni/`）

- `omni/module.yml`：子模块自带的模块入口（`name: hal_espressif`，`enable:
  SOC_FAMILY_ESPRESSIF_ESP32`；该 Kconfig 符号由框架 M23-1 的 `omni/soc/espressif/Kconfig`
  定义，当前尚未定义，因此现有 ARM 构建不会启用本模块）。
- `omni/CMakeLists.txt`：当前是**受保护的空壳**（一旦启用该 family 会 `FATAL_ERROR`）。
  真正的源文件清单、include 与宏将由框架侧 `omni/modules/hal_espressif/`
  （`hal_espressif_runtime`，按 `_runtime` 覆盖约定）基于
  `omni/soc/espressif/esp32s3/files.cmake` 提供，按 M23-1 编译闸门再落地。
  `sdkconfig.h` 的宏映射同样在 M23-1/2 的框架侧生成，不写在本仓库。
- 本仓库仍保持只读子模块：上游 `components/` 文件不因 omni glue 而修改；glue 只增量放在
  `omni/`（与 `lvgl`、`hal_stm32` 等子模块的布局一致）。

## 同步约定

- 上游版本升级（如 IDF 6.1.x patch）时，用同一份选取清单从新 tag 重新复制并提交，提交信息写
  明上游 tag/commit 与差异；不要在本仓库混入多个 IDF 版本的组件。
- 本仓库不使用的组件不要提前复制；需要时按 omni 的 step/编译闸门结果添加。

## git 状态

- 分支：`main`；初始导入提交 `eee7e80600f8d98baa436e994b6f0eb031e06839`
  （`Import ESP-IDF v6.1.1 HAL subset for ESP32-S3 bring-up`）。
- Remote：`origin` = <https://github.com/LuckkMaker/hal_espressif>（用户已创建并推送；本地跟踪
  `origin/main`）。`omni/` glue 以追加提交保存；向 GitHub 推送由维护者执行。
