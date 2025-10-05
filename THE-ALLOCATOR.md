## RetrOS does not enable paging (yet): it instead uses segmentation

Memory is mapped via a **two-level bitmap**. It's an array of uint32_t, where each bit of each integer corresponds to a segment in RAM.
The array is allocated at runtime depending on system's total RAM via a copy of the smaller bitmap of the bootloader's second stage. This way we occupy only the necessary space to map all present memory instead of having an huge array that takes hundreds of KB of RAM without using it. 
Each segment is **64B** large. 
_(Yes, it's bad, and I'm working on it)_

Every allocated pointer has a `SegmentHeader_t` just before it. This structure tells the OS the address of the pointer and how much segments it occupies. 

Memory is allocated by the `genericAlloc` function: it scans the array in search of enough contigues 0s to fit the requested size. 
Once such block is found, the function sets those bits to 1, places the header and returns the pointer.

In the `genericFree` function, we confirm that the pointer is allocated in RAM, and then the function sets the bits that the pointer occupies back to 0, freeing them. 

The allocator provides a  `reserve` function. Let's say you have a static pointer `void* ptr = some_address`. It's a pointer to critical data, so you don't want it to be corrupted. The `reserve` function takes in the pointer and its size and marks the corrisponding segments as occupied. Now you won't have to worry that the allocator might mistakenly think those bytes are free and assign them to an allocation corrupting your data. 

The E820 table is stored at address **0x4000**. 

The allocator provides a `loadMMU` function, to load the allocator initialized by the bootloader's second-stage. If we don't, we will overwrite the kernel. 
The bootloader's second stage uses a stripped-down version of the allocator (`mmuMini.c`): it only defines the `genericAlloc` and `detectRam` functions, the only ones necessary to load the kernel from disk and launch it.

Trivia 1: the allocator is **IMMUNE** to double-frees. A 0 bit remains a 0, you just wasted your time. 