# Secure OTA Firmware Update System (STM32F446RE + ESP32)

A bare-metal bootloader for the STM32F446RE Nucleo that receives a new firmware image over UART (from an ESP32 bridge), writes it to an inactive flash slot, verifies it, and boots it with rollback if it fails.

> Status: in progress. Only items ticked in the phase READMEs are working and tested.

## Hardware
| Part | Use |
|---|---|
| STM32F446RE Nucleo-64 | Bootloader and application |
| ESP32 | Wi-Fi bridge: receives the image and forwards it over UART |
| PC | Python sender, serial terminal |

## Planned flash layout (dual-slot A/B, single-bank flash)
| Region | Sectors | Address | Size |
|---|---|---|---|
| Bootloader | 0-1 | 0x08000000 | 32 KB |
| Settings / metadata | 2 | 0x08008000 | 16 KB |
| Slot A | 5 | 0x08020000 | 128 KB |
| Slot B | 6 | 0x08040000 | 128 KB |

## Roadmap and status
| Phase | Topic | Status |
|---|---|---|
| [1](phases/phase-1-uart-and-foundation/) | UART and foundation | 🟡 In progress |
| [2](phases/phase-2-flash-driver/) | Flash driver | ⬜ Not started |
| [3](phases/phase-3-bootloader-and-jump/) | Bootloader and jump to app (VTOR) | ⬜ Not started |
| [4](phases/phase-4-update-protocol-and-crc/) | Update protocol and CRC | ⬜ Not started |
| [5](phases/phase-5-slots-integrity-rollback/) | Slots, SHA-256, rollback | ⬜ Not started |
| [6](phases/phase-6-failure-testing/) | Failure and interruption testing | ⬜ Not started |
| [7](phases/phase-7-esp32-and-wifi/) | ESP32 over UART, then Wi-Fi | ⬜ Not started |
| [8](phases/phase-8-documentation-and-demo/) | Documentation and demo | ⬜ Not started |

Update this table whenever a phase changes status. Legend: ✅ done, 🟡 in progress, ⬜ not started.

## Reference documents (download separately, not in Git)
UM1724 (board), STM32F446RE datasheet, RM0390 (reference manual), PM0214 (Cortex-M4 programming manual).

See [WORKFLOW.md](WORKFLOW.md) for how files and commits are organised.
