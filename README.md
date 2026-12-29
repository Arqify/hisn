# Hisn

Native x86-64 compiler and standard library for `.hisn` and `.arx`.

## Installation

Download the latest release binary (`hisn-linux-x86_64.tar.gz`) from [Releases](https://github.com/Arqify/hisn/releases) and add `bin/hisnc` to your `PATH`.

## Usage

```bash
# Run directly
hisnc run examples/arx_ui_demo.arx

# Build a native executable
hisnc build examples/http_server.arx -o server
./server
```

## Standard Library

- `std/io.hisn` — File I/O
- `std/str.hisn` — String utilities
- `std/mem.hisn` — Memory & Arena allocator
- `std/net.hisn` — Native TCP & HTTP

## Packages

- `packages/arx-ui` — Modular ARX UI components
