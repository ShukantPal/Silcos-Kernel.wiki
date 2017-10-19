CircuitKernel is the name of software project for creating a hybrid-model kernel & eXecutive software for the Silcos OS. This kernel mixes the models of Linux, Windows NT & implements a UDI device driver model. All this things are under/going-to-be development.

The CircuitKernel is divided into the following subsystems -
1. BootService - Responsible for getting the kernel in a proper running state & parsing pre-boot information.
2. HardwareLayer - Abstracts some hardware-differences in commonly used platform-specific features like pagination
3. KFrameManager - Responsible for the allocations/deallocations of physical page-frames & is a zone-allocator.
4. KMemoryManager - Responsible for the allocations/deallocations of kernel pages & is a zone-allocator.
5. PMemoryManager - Responsible for the management of process address spaces.
5. KObjectManager - Manages the allocation/deallocation of objects & is a slab-allocator.
6. KTaskManager (KRUNNABLE) - Manages the interfacing of concurrent code paths (lower-level of threads) to schedulers.
7. ProcessManager - Manages the creation/sleeping/waking/destruction of processes & their threads, without any IPC.
8. ThreadManager - Manages thread creation/.../destruction & interfacing of them with the KRUNNABLE.
9. CoreScheduler & CFS, RR, RT - Responsible for scheduling classes & scheduling for CFS, RR & RT configurations.
10. KModuleManager - Kernel module manager responsible for loading & dynamic-linking of kernel modules.

### NOTES
1. The CircuitKernel relies on the multiboot specification for getting into its environmental state. For more information, http://download-mirror.savannah.gnu.org/releases/grub/phcoder/multiboot.pdf is link for its documentation.

2. The CircuitKernel uses the ELF ABI for loading & linking its modules. Other binary formats are strictly prohibited for philosophical reasons. 