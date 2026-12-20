# NVIC, SysTick and UART Drivers for TM4C123 (ARM Cortex-M4)

Register-level drivers for the Tiva C TM4C123GH6PM LaunchPad, written without TivaWare.

## NVIC_SysTick

- **NVIC driver:** enable/disable any IRQ and set its priority; enable/disable the system exceptions (memory management, bus and usage faults, SVC, debug monitor, PendSV, SysTick) and set their priorities.
- **SysTick driver:** periodic interrupt with a user callback, start/stop, and a busy-wait delay.
- **Tests (`main.c`):** assert-based checks that every exception enable bit and priority field is written correctly.
- **Demo (`app1.c`):** SysTick cycles the on-board RGB LED every second; a falling edge on switch SW2 (GPIO Port F interrupt, higher priority) pauses it and lights all three colours for 5 s.

## UART0

- Polling UART0 driver: send/receive a byte, a buffer or a `#`-terminated string.
- Demo echoes data back to a PC serial terminal.

```
NVIC_SysTick/  nvic.c/.h, systick.c/.h, main.c (tests), app1.c (demo)
UART0/         uart0.c/.h, main.c (echo demo)
```

## Tools

Embedded C · TI Code Composer Studio · TM4C123GH6PM (ARM Cortex-M4F)

## Credits

ARM course exercises (Edges for Training), 2025. The NVIC header, register map, startup file and UART0 driver come from the course material and keep their author headers; the NVIC and SysTick driver implementations, tests and demo application are my own.
