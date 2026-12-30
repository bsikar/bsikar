# Brighton Sikarskie

Electronic Systems Engineering | Computer Science & Cybersecurity

## RA8 Platform

Open hardware, bare-metal Zig (`0.17.0`) firmware, silicon emulation, and self-hosted CI/HIL infrastructure for Renesas RA microcontrollers ([all `ra8` repos](https://github.com/search?q=user%3Absikar+topic%3Ara8&type=repositories)):

### Core & Infrastructure
- [`bsikar/ra8-firmware`](https://github.com/bsikar/ra8-firmware) -- Bare-metal Zig firmware, register-level HAL, RTOS, networking, storage, and graphics libraries for RA8/RA4 MCUs
- [`bsikar/ra8-emulator`](https://github.com/bsikar/ra8-emulator) -- Arm Cortex-M85/M55/M33 emulator and time-travel debugger (Ethos-U55 NPU, GDB/DAP, RPC, MCP)
- [`bsikar/ra8-hardware`](https://github.com/bsikar/ra8-hardware) -- Open-hardware KiCad 10 schematics, PCBs, `ngspice` simulations, and enclosures (RA8P1 e-reader/DAP, RA8D2 espresso controller)
- [`bsikar/ra8-ci`](https://github.com/bsikar/ra8-ci) -- Self-hosted GitHub Actions scale-set control plane (container, Azure, GCP Spot, Proxmox, Hyper-V), shared Zig cache, and HIL bench orchestrator
- [`bsikar/ra8-vscode`](https://github.com/bsikar/ra8-vscode) -- VS Code extension for `ra8-emulator` (DAP debugger, live display panel, UART console)

### Products
- [`bsikar/ra8-dap-ereader`](https://github.com/bsikar/ra8-dap-ereader) -- Dual-core RA8P1 6" E-Ink e-reader and portable/desktop DAP firmware and virtual board
- [`bsikar/ra8-espresso-controller`](https://github.com/bsikar/ra8-espresso-controller) -- Dual-core RA8D2 Gaggia Classic E24 espresso controller firmware and software simulator

### Libraries
- [`bsikar/ra8-target-model`](https://github.com/bsikar/ra8-target-model) -- Renesas RA8/RA4 memory map, bus, device, and seam symbol model in Zig
- [`bsikar/fw-rpc`](https://github.com/bsikar/fw-rpc) -- Freestanding zero-heap Zig RPC core shared across firmware and emulator
- [`bsikar/zig-mcp`](https://github.com/bsikar/zig-mcp) -- Model Context Protocol (`2025-11-25`) server library in Zig (stdio and Streamable HTTP/SSE)
- [`bsikar/fw-pdf`](https://github.com/bsikar/fw-pdf) -- Freestanding zero-heap Zig PDF 1.7/2.0 and DjVu renderer
- [`bsikar/fw-translate`](https://github.com/bsikar/fw-translate) -- Offline manga/comic translation runtime (Cortex-M85 / Ethos-U55) and model tools

## Other Projects

- [`bsikar/mr18-openwrt`](https://github.com/bsikar/mr18-openwrt) -- OpenWrt JTAG bring-up on the Cisco Meraki MR18 (`QCA9558`/`AR9344`, `AR8035` PHY) with a persistent RGMII RX clock timing fix
- [`Locked-Inc/STAR`](https://github.com/Locked-Inc/STAR) -- Distributed robotics platform combining custom hardware, motor-control firmware, and autonomous navigation