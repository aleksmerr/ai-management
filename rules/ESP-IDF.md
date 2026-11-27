# ESP-IDF Rules

Rules specific to ESP-IDF projects. General embedded rules are in `Embedded.md`, and general C rules in `C.md`.

Priority when rules differ: existing project conventions (see `CLAUDE.md`), then this file, then `Embedded.md`, then `C.md`.

## Before writing code

- Find the target chip and the ESP-IDF version of the project, and check APIs against the documentation for that version.
- Do not use private APIs (names containing `private`, such as `esp_private/` headers). They can change in any release.
- Copy example helper components into the project instead of referencing them inside ESP-IDF.

## Component architecture

- Put each feature or driver in its own component under `components/`.
- Keep `main/` thin: it only initializes components and wires them together.
- Put public headers in `include/` and list it in `INCLUDE_DIRS`. Keep private headers out of `INCLUDE_DIRS`.
- Declare dependencies in `idf_component_register`:
    - `REQUIRES` for components whose headers are included in public headers.
    - `PRIV_REQUIRES` for components used only by source files or private headers.
- Declare the dependencies of every component explicitly. Do not rely on `main` requiring all components automatically.
- Do not make `REQUIRES` or `PRIV_REQUIRES` depend on `CONFIG_` values.
- Keep dependencies one-way and layered (application, services, drivers, ESP-IDF), with no cycles.
- Prefix public symbols with the component name.
- Expose opaque handles and configuration structs instead of global variables.
- Prefix static variables with `s_`.

## External dependencies

- Declare them in `idf_component.yml` with version constraints.
- Never edit `managed_components/`. To change a managed component, copy it into `components/`.
- Never edit `dependencies.lock` by hand.

## Configuration

- Define tunable values, such as pins, stack sizes and timeouts, in the component's `Kconfig`.
- Commit project settings in `sdkconfig.defaults`.
- Do not edit `sdkconfig` by hand.
- Test options with `#if CONFIG_NAME`.
- Initialize every field of a configuration structure. Start from the default macro if one exists (such as `HTTPD_DEFAULT_CONFIG()`), otherwise use designated initializers.

## Errors and logging

- Return `esp_err_t` from functions that can fail.
- Propagate errors with `ESP_RETURN_ON_ERROR` or `ESP_GOTO_ON_ERROR` from `esp_check.h`. `ESP_GOTO_ON_ERROR` needs an `esp_err_t ret` variable and a cleanup label.
- Use `ESP_ERROR_CHECK` only for unrecoverable failures, because by default it aborts the program.
- Use `assert()` only for internal logic bugs or corruption, never for invalid external input. Do not call functions with side effects inside it.
- Log with `ESP_LOGx` and a per-file tag, not `printf`:

```c
static const char *TAG = "sensor";
```

## FreeRTOS

- Give task stack sizes in **bytes**. Vanilla FreeRTOS uses words, ESP-IDF does not.
- Write delays and timeouts with `pdMS_TO_TICKS()`.
- Communicate between tasks through queues, task notifications or event groups rather than shared globals. Protect any state that must be shared.
- Never return from a task function. End a task with `vTaskDelete(NULL)` after cleanup.
- Make sure data passed to a task as its parameter lives as long as the task uses it.
- Avoid deleting a task that runs on another core. Let tasks delete themselves.
- Pin a task to a core only when placement matters (`xTaskCreatePinnedToCore`).
- Choose priorities with the system tasks in mind (Wi-Fi, lwIP, timer, event loop), and make high-priority tasks block or yield.
- Do not use `vTaskSuspendAll()` or disabled interrupts for mutual exclusion on multi-core chips. Use a mutex, or a spinlock critical section.
- Do not call FreeRTOS APIs inside critical sections.
- Size stacks using `uxTaskGetStackHighWaterMark()` measured at peak use, and keep a margin.

## Watchdogs

- A task subscribed to the task watchdog must call `esp_task_wdt_reset()` periodically.

## Events

- Declare event bases with `ESP_EVENT_DECLARE_BASE` in a header, define them once with `ESP_EVENT_DEFINE_BASE`, and declare event IDs as an enum.
- Keep the handler argument valid while the handler is registered, because it is not copied.
- Do not register or unregister handlers on a loop from its own handler, except to unregister that handler.

## NVS

- Keep keys and namespace names at most 15 characters.
- Call `nvs_commit()` after writing, and close handles when done.
- Handle `nvs_flash_init()` errors. Erasing the partition recovers from `ESP_ERR_NVS_NO_FREE_PAGES` but destroys the stored data.
- Use NVS for small values, and a filesystem for large data.

## Interrupts

- Call only the `FromISR` variants of FreeRTOS functions.
- Do not call `ESP_LOGx` in an ISR. If logging is unavoidable, use `ESP_DRAM_LOGx` sparingly, with the tag in DRAM (`DRAM_STR()`).
- Use `ESP_INTR_FLAG_IRAM` only if the ISR must run while the flash cache is disabled. Then all code it calls must be in IRAM (`IRAM_ATTR`) and all data it reads, including constants, in DRAM (`DRAM_ATTR`).

## Drivers and memory

- Use the current driver APIs in new code (for example `driver/i2c_master.h` and `driver/gptimer.h`), not the legacy ones.
- Use `heap_caps_malloc` when memory needs specific properties, such as `MALLOC_CAP_DMA` or `MALLOC_CAP_SPIRAM`. Check the result for `NULL`.
- Exception to `Embedded.md`: dynamic allocation after initialization is acceptable where ESP-IDF APIs or variable-size data require it. Outside ISRs only, and free it reliably.
- Declare constant data `const` so that it stays in flash.
- When diagnosing memory problems, check the largest free block as well as the total free heap.

## Security

- Enable Secure Boot and flash encryption (Release mode) on production devices.
- Burning eFuses is irreversible. Never do it, or enable features that do it, without the user's explicit approval.
- Use TLS with server certificate verification for external communication, and never disable it.
- Deliver OTA updates over a secure transport, and use rollback so new firmware is confirmed only after verification.
- Protect secrets stored in NVS with NVS encryption, and never commit signing keys.

## Verification

- Put component unit tests in the component's `test/` subdirectory, or in a test app.