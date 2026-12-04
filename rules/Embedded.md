### EMBEDDED

- Take pins, registers and timings from the datasheet, schematic or errata; if they are missing, ask, never guess
- Keep ISRs short and non-blocking: no delays, no allocation, only interrupt-safe calls; defer work to a task
- `volatile` for registers and ISR-shared data, but it doesn't make access atomic: protect shared data with atomics or
  a short critical section
- No dynamic allocation in hot paths
- Give every wait on hardware a timeout and handle it; make tick comparisons wraparound-safe
- Keep DMA buffers aligned, in a DMA-capable region and valid until the transfer ends
- Release memory, handles and drivers on every error path
- Validate data from sensors and links (range, length, checksum)
- Keep flash/NVS reads and writes to a minimum (e.g. save a brightness slider's value when it's released, not on every
  value change while dragging)
- Stored data: survive power loss mid-write, fall back to safe defaults on bad data, and never erase it to recover from
  an error without saying what is lost
- Ask before flashing or erasing a device, burning fuses, or changing the bootloader, clock, power or pin settings
- Say what was only compiled, what was tested on hardware, and what wasn't checked
- In `issue.md`, also require the chip, board revision and SDK/toolchain version; ask for them if missing
- In `plan.md`, also list:
  - The impact on stack, heap, flash and RAM, and on task priorities and timing
  - Risks to ISR safety, concurrency, watchdogs and blocking calls
  - For each step, the check on hardware (log line, measurement, observed behaviour) apart from the build and host tests
