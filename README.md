# Basic Kernel

A minimal 32-bit x86 Multiboot kernel written in NASM assembly and C, runnable in QEMU.

![Kernel running in QEMU](demo.png)

## How it works

- `kernel.asm` — declares the 32-bit Multiboot header (`0x1BADB002`), disables interrupts, sets up an 8 KB stack, and calls `kmain`.
- `kernel.c` — clears the 80×25 VGA text buffer at `0xb8000` and writes a string in green on black.
- `link.ld` — links the kernel as `elf32-i386` with `.text` starting at `0x100000`.
- `basic bootloader/` — standalone x86 bootloader experiment.

## Build and run

Prerequisites: `nasm`, 32-bit `gcc` multilib, `ld`, and `qemu-system-i386`.

```sh
make        # assemble, compile, and link kernel
make run    # boot kernel in QEMU
make clean  # remove build artifacts
```

## Acknowledgement

Based on Arjun Sreedharan's [Kernels 101 – Let's write a Kernel](https://arjunsreedharan.org/post/82710718100/kernels-101-lets-write-a-kernel).

## License

[MIT](LICENSE)
