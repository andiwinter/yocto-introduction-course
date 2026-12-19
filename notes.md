# Compiling
  - Worked as expected, no issues
  - file arch/arm64/boot/Image
    arch/arm64/boot/Image: Linux kernel ARM64 boot executable Image, little-endian, 4K pages

# Starting Kernel from U-boot terminal
  - First try
    ```text
    setenv bootargs "console=serial0,115200"
    U-Boot> booti ${kernel_addr_r} - ${fdt_addr_r}
    Bad Linux ARM64 Image magic!
    --> forgot to load Image and DTB
  - Second try
    ```text
    fatload mmc 0:1 ${kernel_addr_r} Image
    Card did not respond to voltage select! : -110
    ** Bad device specification mmc 0 **
    Couldn't find partition mmc 0:1
    Can't set block device
    --> need to switch to mmc 1:1
  - Third try
    ```text
    U-Boot> mmc dev 1
    U-Boot> fatload mmc 1:1 ${kernel_addr_r} Image
    29182464 bytes read in 1242 ms (22.4 MiB/s)
    U-Boot> fatload mmc 1:1 ${fdt_addr_r} bcm2711-rpi-4-b.dtb
    36792 bytes read in 18 ms (1.9 MiB/s)
    U-Boot> booti ${kernel_addr_r} - ${fdt_addr_r}
    Moving Image from 0x80000 to 0x200000, end=1e70000
    ## Flattened Device Tree blob at 02600000
    Booting using the fdt blob at 0x2600000
    Working FDT set to 2600000
    Using Device Tree in place at 0000000002600000, end 000000000260bfb7
    Working FDT set to 2600000
    Starting kernel ...
    --> kernel seem to start but received no logging, need to find correct setting for serial
  - Fourth try, now everything is fine!
    ```text
    U-Boot> setenv bootargs "earlycon console=ttyS0,115200n8"
    U-Boot> booti ${kernel_addr_r} - ${fdt_addr_r}
    Moving Image from 0x80000 to 0x200000, end=1e70000
    ## Flattened Device Tree blob at 02600000
    Booting using the fdt blob at 0x2600000
    Working FDT set to 2600000
    Using Device Tree in place at 0000000002600000, end 000000000260bfb7
    Working FDT set to 2600000

    Starting kernel ...

    [    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd083]
    [    0.000000] Linux version 6.18.68-v8-andiwinter+ (andiw@Yoga) (aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0, GNU ld (GNU Binuti6
    [    0.000000] KASLR enabled
    [    0.000000] Machine model: Raspberry Pi 4 Model B Rev 1.4
    [    0.000000] earlycon: bcm2835aux0 at MMIO32 0x00000000fe215040 (options '115200n8')
    [    0.000000] printk: legacy bootconsole [bcm2835aux0] enabled
    [    0.000000] efi: UEFI not found.
    [    0.000000] Reserved memory: created CMA memory pool at 0x0000000037400000, size 64 MiB
    [    0.000000] OF: reserved mem: initialized node linux,cma, compatible id shared-dma-pool
    [    0.000000] OF: reserved mem: 0x0000000037400000..0x000000003b3fffff (65536 KiB) map reusable linux,cma
    [    0.000000] OF: reserved mem: 0x000000003ef63400..0x000000003ef634ab (0 KiB) nomap non-reusable nvram@0
    [    0.000000] NUMA: Faking a node at [mem 0x0000000000000000-0x000000007fffffff]
    [    0.000000] NODE_DATA(0) allocated [mem 0x7fbf5000-0x7fbf7d7f]
    [    0.000000] Zone ranges:
    [    0.000000]   DMA      [mem 0x0000000000000000-0x000000003fffffff]
    [    0.000000]   DMA32    [mem 0x0000000040000000-0x000000007fffffff]
    [    0.000000]   Normal   empty
    [    0.000000] Movable zone start for each node
    [    0.000000] Early memory node ranges
    [    0.000000]   node   0: [mem 0x0000000000000000-0x000000003b3fffff]
    [    0.000000]   node   0: [mem 0x0000000040000000-0x000000007fffffff]
    [    0.000000] Initmem setup node 0 [mem 0x0000000000000000-0x000000007fffffff]
    [    0.000000] On node 0, zone DMA32: 19456 pages in unavailable ranges
    [    0.000000] percpu: Embedded 33 pages/cpu s96280 r8192 d30696 u135168
    [    0.000000] Detected PIPT I-cache on CPU0
    [    0.000000] CPU features: detected: Spectre-v2
    [    0.000000] CPU features: detected: Spectre-v3a
    [    0.000000] CPU features: detected: Spectre-v4
    [    0.000000] CPU features: detected: Spectre-BHB
    [    0.000000] CPU features: kernel page table isolation forced ON by KASLR
    [    0.000000] CPU features: detected: Kernel page table isolation (KPTI)
    [    0.000000] CPU features: detected: ARM erratum 1742098
    [    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
    ...
