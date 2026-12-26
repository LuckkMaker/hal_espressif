# hal_espressif module glue entry (omni side).
# The framework-side omni/modules/hal_espressif/ manifest owns source selection
# through omni/soc/espressif/esp32s3/files.cmake. This entry stays a guarded
# scaffold so enabling the family before that runtime module exists cannot link
# against an empty HAL.
add_library(omni_module_hal_espressif INTERFACE)

if(CONFIG_SOC_FAMILY_ESPRESSIF_ESP32)
    message(FATAL_ERROR
        "hal_espressif glue is not implemented yet: add the framework-side "
        "omni/modules/hal_espressif/ runtime module (M23-1) before enabling "
        "SOC_FAMILY_ESPRESSIF_ESP32.")
endif()
