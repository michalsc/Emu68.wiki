# Emu68 on Bare-Metal AArch64

## Introduction

On this wiki page I will collect information necessary for me to port and run Emu68 on the AArch64 architecture. It should be not only usable for (obviously) me; anyone trying to step into bare-metal coding on the 64-bit arm architecture could eventually find it useful.

## Header for the bootloader

In order to satisfy uboot bootloader, the kernel binary has to start with appropriate header. Let's look how it is defined (quoted after <https://www.kernel.org/doc/Documentation/arm64/booting.txt>):

    u32 code0;              /* Executable code */
    u32 code1;              /* Executable code */
    u64 text_offset;        /* Image load offset, little endian */
    u64 image_size;         /* Effective Image size, little endian */
    u64 flags;              /* kernel flags, little endian */
    u64 res2 = 0;           /* reserved */
    u64 res3 = 0;           /* reserved */
    u64 res4 = 0;           /* reserved */
    u32 magic = 0x644d5241; /* Magic number, little endian, "ARM\x64" */
    u32 res5;               /* reserved (used for PE COFF offset) */

All fields in the header are LittleEndian. The first two entries are two AArch64 instructions used to jump into the actual kernel. Usually it is just a branch, like ``b start_of_my_kernel`` or something similar. Why there is a place for two of them? Very simple. One could be for example something like ``1: adr xn, 1b`` to pass the physical address where the kernel is located. Another interesting application is using the first opcode to generate the 2-byte header of an EXE file: ``MZ``. In such case the first opcode does effectively nothing, it cal be any opcode having the two lowmost bytes looking like ``MZ``, while the second one is used to perform the branch. That way it is possible to embed the typical PE header of an executable and to generate an image which is valid for both uboot and efi.

The ``text_offset`` field is a load offset of the image, typically with a value of 0x80000. The bytes below the offset down to beginning of the 2MB page are either unused by the kernel or could be taken for a temporary stack.

The ``image_size`` specifies amount of RAM which has to be free for kernels use once it is started. It does not have to be the physical size of the file. On Emu68 this field is used to tell the bootloader how much RAM will the kernel consume; usually it is set to 16 megabytes or more. I'm using this space for .bss section and as a memory pool for kernels use.

The ``flags`` are telling bootloader whether the kernel is running in Big- or in Little-Endian mode, what is the base size of a MMU page (on AArch64 it can be 4K, 16K or 64K). The flags are also telling the bootloader if the kernel should be loaded at lowmost part of DRAM, in case it cannot use the memory below its own load address. The bootloader is allowed to refuse loading the kernel if the requirements specified in ``flags`` are not met on the hardware.

Finally the ``magic`` field consisting of ``ARMd``, or ``ARM\x64`` if you prefer hexadecimal mode is used to indicate that the image is a valid AArch64 boot image.

The header on Emu68 is embedded in the asm startup code and looks like this:

    asm("   .section .startup           \n"
    "       .globl _start               \n"
    "       .globl _boot                \n"
    "       .type _start,%function      \n"
    "_boot: b       _start              \n"
    "       .long   0                   \n"
    "       .quad " xstr(L64(0x00080000)) " \n"
    "       .quad " xstr(L64(KERNEL_RSRVD_PAGES << 21)) "\n"
    #if EMU68_HOST_BIG_ENDIAN
    "       .quad " xstr(L64(0xb)) "    \n"
    #else
    "       .quad " xstr(L64(0xa)) "    \n"
    #endif
    "       .quad 0                     \n"
    "       .quad 0                     \n"
    "       .quad 0                     \n"
    "       .long " xstr(L32(0x644d5241)) "\n"
    "       .long 0                     \n"
    ".byte 0                            \n"
    ".align 4                           \n"
    ".string \"$VER: Emu68.img " VERSION_STRING_DATE "\"\n"
    ".byte 0                            \n"
    ".align 5                           \n"

The startup code is inserted into a C source file, that's why I have the asm section. I am also using macros (``L32()``, ``L64()``) to convert constants into LittleEndian mode, regardless on the setting of gcc compiler. The header is followed by a version string, which is a very handy way of embedding the kernel version into the file. It has been borrowed from Amiga world, where every single executable had it. After expanding the ``VERSION_STRING_MACRO`` my header looks e.g. like this: ``$VER: Emu68.img 0.1-alpha-1 (10.01.2020) git: 1f0294b,dirty``. Version number is taken from git tag, it is followed with the build date and finally with git hash. Since the code has been modified after last git commit, it has a "dirty" mark at the end of the version string.

## Memory management unit (MMU)

### Emu68 memory layout on AArch64

The address space of AArch64 is split into two halves - the user space resides in the lower and the kernel space resides usually in the upper half. The size of both can, but does not have to, be equal. For Emu68 I have decided for following memory layout:

    0x0000000000000000 - 0x00000000xxxxxxxx : User RAM, cacheable
    0x00000000xxxxxxxx - 0x00000000yyyyyyyy : -gap-
    0x00000000zzzzzzzz - 0x00000000pppppppp : MMAPed registers, peripherals, device memory type
    0x00000000pppppppp - 0xffffff7fffffffff : -gap-
    0xffffff8000000000 - 0xffffff8000ffffff : Emu68 code, JIT cache
    0xffffff8001000000 - 0xfffffffeffffffff : -gap-
    0xffffffff00000000 - 0xffffffffffffffff : Mirror of the 4GB, non-cacheable, supervisor only

Short explanation. The RAM visible by M68k code will always start at a virtual address 0. If this does not correspond to the actual memory map of the AArch64, all necessary pages needed to fulfill the requirement will be taken from the top of available RAM. Further, the MMIO space of the CPU remains in the lower half of the address space and is accessible for the M68k. It is necessary in case where the M68k code wants to talk with the peripherals, e.g. in hardware drivers.

The Emu68 kernel itself is first loaded to an arbitrary location by the bootloader. On both RaspberryPi and on uboot equipped machines the kernel is loaded always at a fixed (or kernel-defined) offset from a 2MB page boundary? Why 2MB? Because that way it is possible to create simplistic MMU mapping at very early boot strage without having to deal with too many translation levels.
