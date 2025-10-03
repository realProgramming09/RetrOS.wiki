## RetrOS doen not have many syscall available, but they are enough to get a pleasant user experience.
 In this article, I will explain hot to use them, what are their parameters and how do they work.
The syscall function is defined as `syscall(uint32_t eax, uint32_t ebx, uint32_t ecx, uint32_t edx)`.
It's called via the **int 0x30**.

The files that implement and handle syscalls are `kernel/core/syscallHandler.c` and `user/kernelAPI.c`

### SYSCALL 0: MALLOC
#### Allocates _ebx_ bytes on RAM, returning the pointer in _eax_
`void* ptr = malloc(size)` -> `syscall(SYSCALL_MALLOC, size, NULL, NULL)`

### SYSCALL 1: FREE
#### Frees the pointer in ebx.
`free(ptr)` -> `syscall(SYSCALL_FREE, ptr, NULL, NULL)`

### SYSCALL 2: REALLOC
#### Reallocs the pointer in ebx to ecx bytes
`realloc(ptr, size)` -> `syscall(SYSCALL_REALLOC, ptr, size, NULL)`

### SYSCALL 3: PRINT
#### Prints the char* in ebx directly. The format should be handled by the user.
`printf(string)` -> `syscall(SYSCALL_PRINT, string, size, NULL)`

### SYSCALL 4: GETCHAR
#### Gets a single char from keyboard and copies it into eax
`char c = getchar()` -> `syscall(SYSCALL_GETCHAR, NULL, NULL, NULL)`

### SYSCALL 5: SCAN
#### Receives a buffer in ebx, its size in ecx and stores in the buffer a string from keyboard
`scanf("%s", buffer)` -> `syscall(SYSCALL_SCAN, buffer, bufferSize, NULL)`

### SYSCALL 6: OPEN
#### Opens a file of path ebx. Stores in eax a pointer to file's contents on RAM, in ebx the file's size and in ecx its path.
`FILE* file = open(path)` -> `syscall(SYSCALL_OPEN, path, NULL, NULL)` (now in ebx is path, in ecx file->contents and in edx file->size)

### SYSCALL 7: WRITE
#### Writes a buffer stored in ecx and size edx into a file of path ebx
`flushFile(file)` -> `syscall(SYSCALL_WRITE, file->path, file->contents, file->size)`

### SYSCALL 8: EXIT
#### I don't know to implement this yet...

##à SYSCALL 9: WRITECOM
#### Sends a buffer stored in ebx of size ecx via serial port 1 (for now)
`sendCOM(COM1, buffer, size)` -> `syscall(SYSCALL_WRITECOM, buffer, size, NULL)`