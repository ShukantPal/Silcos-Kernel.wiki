# BootService

The BootService is responsible for getting the kernel in its environmental state & parsing the pre-boot stuctures or multiboot information. This part of the kernel is inside each platform-specific folder -

## Booting on the IA32 platform

The kernel starts executing code from the file `KernelHost/Source/IA32/Boot/InitRuntime.asm` which initializes the kernel runtime environment. The symbol `InitRuntime` (alias to `InitRuntime`) marks the entry-point of the kernel, although the InitRuntime_ label is used in code. Once the kernel gets control, it follows this procedure -

a. All interrupts for the boot-strap processor are turned off using `CLI` so that any device (like the PIT, PS/2 keyboards, PS/2 mouses, etc.) cannot trigger an interrupt which cannot be handled until the IDT is loaded.

b. The kernel loads the `bsGDTPointer` (boot-strap GDT pointer struct) using the `LGDT` instruction, as the one loaded by the bootloader cannot be trusted upon. All segment-registers are reloaded using the proper segment-selectors - 0x8 is the kernel-code selector and 0x10 is the data selector.

c. The bounds of the multiboot-information table are stored into the `admMultibootTableStart` and `admMultibootTableEnd`   DWORDs. Note that the `EBX` register holds the address of this table and `[EBX]` holds its size.

d. `InitRuntime_' loads `InitEntrance` into the `EDX` register and jumps off directly to `InitPaging` in `Paging/86InitPaging.asm`. Once pagination is enabled and page-tables have been loaded, the initialization routine will come back to `InitEntrance`.

e. Once paging is enabled and the higher-half kernel is usable, the `InitEntrance` routine loads the `ESP` register with the `KernelStack`'s end.

f. The `LoadMultibootTable` function is called so that the required variables and pre-initialization routines can be called.

g. The C++ global object constructors are called in a loop fashion.

h. The 'Main' function is called to do further initialization.