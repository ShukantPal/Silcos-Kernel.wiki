# BootService

The BootService is responsible for getting the kernel in its environmental state & parsing the pre-boot stuctures or multiboot information. This part of the kernel is inside each platform-specific folder -

## Booting on the IA32 platform

Since the Initor module has been used, the Silcos boot process has significantly changed. The `Initor` module gets loaded at the 0x100000 address by the bootloader, as the kernel - but instead, it actually loads rest of the kernel modules. See the Initor page for more information. TODO: fix this page to add more details