# Memory Management - Buddy Allocator

The kernel uses the buddy technique to divide memory into partitions to satisfy requests. It makes the use of splitting blocks of memory into halves until it 'best fits' the request. Every request is satisfied with blocks of memory having the size 2<sup>n</sup>

The kernel separates the memory-allocation interface from its allocation-algorithm(s). Buddy allocator is one such allocation-technique which is used in the PMA & VMA (namely KFrameManager & KMemoryManager).

The buddy allocation algorithm is technique which divides the memory into blocks to satisfy memory requests. The kernel uses a binary buddy-allocator, which is not discussed here, with two improvements - 1. Super-blocks & 2. Multiple lists for each block-type. See http://www.cs.au.dk/~gerth/papers/actainformatica05.pdf for details.