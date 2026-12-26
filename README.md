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

> 注意：本仓库**还没有** omni 的 CMake/Kconfig `sdkconfig.h` 适配层；按 D10/D11，omni 只在
> M23-1 编译闸门中取所需源文件，glue/port 放在 omni 仓的 `omni/soc/espressif/...` 等位置，
> 不改写本仓库的上游文件（若必须补丁，应记录在 omni 的 plan/records 中并说明）。

## 同步约定

- 上游版本升级（如 IDF 6.1.x patch）时，用同一份选取清单从新 tag 重新复制并提交，提交信息写
  明上游 tag/commit 与差异；不要在本仓库混入多个 IDF 版本的组件。
- 本仓库不使用的组件不要提前复制；需要时按 omni 的 step/编译闸门结果添加。

## 本地 git 状态

- 分支：`main`；初版提交：`Import ESP-IDF v6.1.1 HAL subset for ESP32-S3 bring-up`
- **Remote: 尚未配置**。用户推送后可执行：
  `git remote add origin <github-url> && git push -u origin main`。
- 推送后由 omni-embedded 仓把本目录注册为子模块并锁到对应 commit。
