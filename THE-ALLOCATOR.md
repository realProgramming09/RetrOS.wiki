## RetrOS does not enable paging (yet): it instead uses segmentation

Memory is mapped via a **two-level bitmap**. It's an array of 65536 uint32_t, where each bit of each integer corresponds to a segment in RAM.
Each segment is **128B** large. 
_(Yes, it's bad, and I'm working on it)_

Every allocated pointer has a SegmentHeader_t just before it. This structure tells the OS the address of the pointer and how much segments it occupies. 

Memory is allocated by the `genericAlloc` function: it scans the array in search of enough contigues 0s to fit the requested size. 
Once such block is found, the function sets those bits to 1, places the header and returns the pointer.

In the `genericFree` function, we confirm that the pointer is allocated in RAM, and then the function sets the bits that the pointer occupies back to 0, freeing them. 

The allocator provides `requestPage` and `freePage` functions: the first searchs for an entry in the bitmap that's equal to 0 and returns it in a **Page_t** structure, the other one frees the entry. It's **MUCH FASTER** at allocating large amounts of data (doesn't have to loop through every bit). 

The E820 table is stored at address **0x4000**. 

Trivia: the allocator is **IMMUNE** to double-frees. A 0 bit remains a 0, you just wasted your time. 

The allocator provides a `loadMMU` function, to load the allocator initialized by the bootloader's second-stage. If we don't, we will overwrite the kernel. 
The bootloader's second stage uses a stripped-down version of the allocator (`mmuMini.c`): it only defines the `genericAlloc` and `detectRam` functions, the only ones necessary to load the kernel from disk and launch it. 