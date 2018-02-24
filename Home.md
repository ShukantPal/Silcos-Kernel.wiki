# Silcos Kernel

The silcos kernel aims to build a platform for running highly modular and secure systems. Its design allows extensions and modules to be configured in a highly secure and controlled manner, going to the extent of building a in-kernel JIT-framework (in the future). It was and is designed for being compatible with the linux kernel from the user-space, and therefore, compatible with most linux-based applications. It’s main goal is to provide a robust and stable platform for building a operating system, and also giving a common application-framework for all OS software built on top it, therefore, a OS-independent software environment.

This documentation is for developers who have slight knowledge of system programming and the IA32/64 architectures. For in-depth explanation of these techniques refer to the [OSDev Wiki](http://wiki.osdev.org/Main_Page) because here we focus on what makes the kernel unique.

## Source Tree

The kernel source is highly organized and divides the kernel code with respect to modules. Each module is compiled and loaded separately at boot time and holds its own responsibility. All builtin modules are dependent on each other and reference external symbols, by using header files in the common `Interface/` folder.

Each `KernelModule` folder contains four subfolders - `Source`, `Compile`, `Build`, and `Wiki` and a `Makefile`.

**i) Source -** The source folder contains the source code of the module. The source code could further be divided into folder based upon the level of complexity and division of work in the module. Every source file is compiled as a separate unit with GCC.

**ii) Compile -** The compile folder contains the object files corresponding to each source file in the same directory structure as the source folder.

**iii) Build -** The build folder contains the *.so file after linking all object files.

**iv) Wiki -** This folder contains various Markdown files for documenting the kernel source externally.

**iv)

## Composition

The kernel is composed of various modules which unify to provide executive services. The following modules are (built-in) required for a complete in-kernel environment - 

**KernelHost -** _This module initializes the kernel and links all other modules. It essentially hosts the kernel environment and provides the most basic services - memory management facilities. The whole kernel infrastructure is dependent on a reliable memory allocation system and care is taken to remove 99% bugs in it as they will easily take the whole system down. It is the largest module and is the only one to be implemented as a position-independent executable (other modules are shared libraries)._

**HAL -** _This module abstracts the underlying architectural differences on different machines. It allows other modules to use low-level services of hardware without compromising their platform-independent nature. It generally covers the area of processor-topology, inter-processor interrupts, symmetric multiprocessing & application processor bootup, etc. It was earlier a part of the Microkernel which was split into KernelHost, HAL & ExecutionManager._

**ModuleFramework (com.silcos.circuit.mdfrwk.*) -** _This module provides basic software utilities like data-structures, Object, new & delete, memory heap and many other abstractions for kernel-applications._

**ObjectManager (com.silcos.circuit.obmgr.*) -** _This module provides high-level object abstractions and organizes active-state objects into a hierarchy allowing them to be accessed by name & automatically destroy them, when no user-space handles exist towards them. It also helps user-space services to communicate through objects & their names._

**ResourceManager (com.silcos.circuit.rsmgr.*) -** _This module is responsible for resource-tracking and allocation techniques like demand-paging, PFRA, page-level management, memory-caches, allocators above KPage & Slab, etc. It also manages the lifecycle of processes and gives various forms of IPC._

**ExecutionManager (com.silcos.circuit.exemgr.*) -** _This module is responsible for high-level task management, threading, deferred interrupts, thread-groups, virtual processors, kernel-to-userspace communication, etc._ Prior to Silcos 2.05 versions, this module was actually a part of the Microkernel which has been split into three parts (KernelHost & HAL also included).

### _**NOTES**_
**1. The kernel relies on the multiboot specification for getting into its environmental state. For more information,** http://download-mirror.savannah.gnu.org/releases/grub/phcoder/multiboot.pdf is link for its documentation.

**2. The kernel uses the ELF ABI for loading & linking its modules. Other binary formats are strictly prohibited for specific reasons.**