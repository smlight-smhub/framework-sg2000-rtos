# Framework for SMLIGHT SMHUB (SG2000 RTOS)

This repository serves as the core, generic bare-metal Software Development Kit (SDK) for the **SMLIGHT SMHUB** hardware architecture, which is based on the SG2000 SoC. It provides the low-level operating system fundamentals required to execute code on the heterogeneous RISC-V C906L core.

It was created to support the native integration of ESPHome onto the SMHUB hardware rtos core.

## Components Included

This framework bundles the following critical SDK components:
- **FreeRTOS Kernel:** Pre-configured for the RISC-V RV64 architecture and tuned for the C906L core.
- **SMHUB HAL (`smhub-hal`):** The pristine, rewritten hardware abstraction layer for the SG2000. It maps perfectly to the mainline Linux device topologies for clocks, soft resets, and pin multiplexing, ensuring 100% architectural compatibility with the U-Boot hardware gatekeeper.
- **OpenAMP & libmetal:** The IPC (Inter-Processor Communication) stack. This provides the virtio/RPMsg layer allowing the RTOS to seamlessly exchange Protobuf payloads with the Linux `smhub-broker` daemon over the `0x8FC10000` shared memory region.
- **Boot Entry & Memory Maps:** Contains `smhub_lscript.ld` and `smhub_board_memmap.ld`, strictly defining the isolated 1.875MB DRAM region allocated exclusively to the RTOS.

## Usage (PlatformIO)

This framework is natively designed to be consumed by the [platform-sg2000](https://github.com/smlight-smhub/platform-sg2000.git) registry package. When building EPSHome via PlatformIO, the build manager will automatically fetch this framework, merge it with your local application code (e.g., overriding the weak `app_setup` and `app_loop` symbols), and statically link the payload.

---

*(C) 2026 SMLIGHT All rights reserved.*
