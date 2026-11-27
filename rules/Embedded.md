# Embedded Rules

Rules for any embedded project. Language rules are in `C.md`, and framework rules in their own files (such as `ESP-IDF.md`).

Priority when rules differ: existing project conventions (see `CLAUDE.md`), then the framework file, then this file, then `C.md`.

## Know the hardware

- Identify the MCU, board, toolchain and memory limits before writing code.
- Take pins, registers and timings from the datasheet, reference manual, schematic and errata. If they are missing, ask. Never guess them.

## Hardware access

- Use `volatile` for hardware registers and data shared with ISRs. Do not rely on it for atomicity or synchronization.
- Use fixed-width types, and do not assume endianness or structure padding.
- Keep hardware access behind a driver layer, so that application logic can be tested on a PC.
- Name register masks and bit positions.
- Respect the access rules of each register, such as write-one-to-clear bits and reserved fields.

## Memory

- Avoid dynamic allocation after initialization.
- Avoid recursion and large stack buffers.
- Check flash and RAM usage after a change.
- Release memory, handles and drivers on every error path.
- Respect the alignment and memory region requirements of DMA buffers, and keep them valid until the transfer ends.

## Interrupts

- Keep ISRs short, and defer the work to the main loop or a task.
- Never block, delay, or allocate or free memory in an ISR.
- Call only interrupt-safe functions.
- Protect data shared with other code, using atomic access or a short critical section.
- Clear the interrupt flag as the hardware requires.

## Timing and concurrency

- Give every wait on hardware a timeout, and handle it.
- Make timer comparisons safe against counter wraparound.
- Do not use calibrated empty loops for timing. Use timers.
- Never busy-wait for something that can be blocked on or signalled by an interrupt.
- Keep critical sections short, with no blocking calls inside them.

## Non-volatile memory

- Handle power loss during a write, so that valid data is never left half updated.
- Verify stored data, for example with a checksum, and fall back to safe defaults.
- Limit write frequency to protect against wear.
- Version the layout of stored data, so that firmware updates can migrate it.
- Check the result of every initialization, read, write and commit.
- Never erase stored data to recover from an error without considering what is lost.

## Reliability

- Put outputs in a safe state at startup and after a fault.
- Use a watchdog, and feed it only when the system is healthy.
- Treat a watchdog timeout as a problem to investigate. Shorten the work before raising the timeout.
- Validate data from sensors and communication links, including range, length and checksum.

## Safety when working on hardware

- Ask before flashing or erasing a device, writing fuses or changing the bootloader.
- Confirm any change to clock, power or pin settings that could damage the board.
- State what was only compiled, what was simulated and what was tested on hardware.
