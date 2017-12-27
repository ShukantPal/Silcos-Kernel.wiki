# Memory Management - Buddy Allocator

See [this]http://www.cs.au.dk/~gerth/papers/actainformatica05.pdf for details.

In the kernel, allocation techniques and the actual memory allocator are separated by well-defined interfaces. The buddy allocator is situated in - `**Interface/Memory/BuddyAllocator.hpp & CoreX/Memory/BuddyAllocator.cpp**` .

### **BuddyAllocartor**

The BuddyAllocator class unifies the allocation & deallocation techniques into one object. It uses the following data structures -

 **1.  Buddy Block Descriptors -** These are C++ structs that contain active-state information about a single-block of memory (i.e. page) and can be inherited also. Thus, the BuddyAllocator uses two fixed variables - **`entrySize`** which contains the total size of the descriptor, and **`entryTable`** which points the table of descriptors (given by client) in memory.

 **2. Data related to linked-lists of available buddy-blocks** - There is a list for each (lower-order, upper-order) pair of superblock, each placed in the **`blockLists`** array. It contains all the list sequentially in the following fashion (for each superblock with orders) -

(0,0),

(0,1), (1,1),

(0,2), (1,2), (2,2),

...

(n,0), (n,1), ... (n,n-1), (n,n).

You can think of it as a **_array of arrays where the upper-order is the indice for the top array and lower-order is the indice for the child array, with each child array having upto `upper-order + 1` number of elements._**

Each block-list contains has a corresponding bit associated with it, to indicate if it is empty or contains atleast **one** block. The bits are arranges in a array of **`unsigned short`** having **`highestOrder + 1`** elements. Here, **`highestOrder`** is the maximum allowable request for the allocator (defined by client). In this array **`(listInfo)`** ,

         i) The **0th** element contains **16-bits** each of indicate the **presence of any super-block of the corresponding upper-order**. For example, if the 1st bit is set in the 0th element (also **`LV_MAIN`** macro is used in place of 0), that means a super-block having a upper-order of 1 is present (not knowing the lower-order but).

         ii) The **(lower-order + 1)th** element in the array also containing **16-bits** indicate the presence of a super-block of the **lower-order (or index - 1)** lower-order and the **upper-order given by the offset of the bit**. This means if the 2nd bit of **listInfo[4]** is set then the super-block (2, 3) is present (the **`LV_SUB(lower-order)`** is used for getting the index).

Here, we know that **each element contains 16-bits so the maximum upper-order in the allocator is 16.**