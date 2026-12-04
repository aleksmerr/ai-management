### ESP-IDF

- Treat `managed_components/` and `sdkconfig` as vendor/generated: ask before touching them; never edit
  `dependencies.lock` by hand
- Check APIs against the docs for the project's ESP-IDF version and target chip; no private APIs (`esp_private/`)
- New drivers use the current APIs (e.g. `driver/i2c_master.h`, `driver/gptimer.h`), not the legacy ones
- Components: public headers in `include/`, `REQUIRES` only for headers used in public headers, everything else
  `PRIV_REQUIRES`; no dependency cycles; keep `main/` thin
- Prefix public symbols with the component name and static variables with `s_`
- Tunables (pins, stack sizes, timeouts) go in the component's `Kconfig`; test options with `#if CONFIG_X`
- Start config structs from the default macro (e.g. `HTTPD_DEFAULT_CONFIG()`) or designated initializers
- Errors: return `esp_err_t`; propagate with `ESP_RETURN_ON_ERROR` / `ESP_GOTO_ON_ERROR` (needs `esp_err_t ret` and a
  cleanup label); `ESP_ERROR_CHECK` only for unrecoverable failures, because it aborts
- Log with `ESP_LOGx` and a per-file `TAG`; no `ESP_LOGx` in ISRs
- FreeRTOS: stack sizes are in bytes, not words; delays with `pdMS_TO_TICKS()`; never return from a task function
  (`vTaskDelete(NULL)` after cleanup); no FreeRTOS calls inside critical sections; only `FromISR` variants in ISRs
- Mutual exclusion on multi-core chips: a mutex or spinlock critical section, not `vTaskSuspendAll()`
- Size stacks from `uxTaskGetStackHighWaterMark()` at peak use, with a margin
- `ESP_INTR_FLAG_IRAM` only if the ISR must run with the flash cache off; then all its code is `IRAM_ATTR` and its data
  `DRAM_ATTR`
- NVS: keys and namespaces at most 15 characters; `nvs_commit()` after writes; close handles; erasing on
  `ESP_ERR_NVS_NO_FREE_PAGES` destroys stored data; large data goes in a filesystem
- Event handler arguments aren't copied: keep them valid while the handler is registered
- Never burn eFuses or enable features that do without explicit approval; never disable TLS certificate verification
