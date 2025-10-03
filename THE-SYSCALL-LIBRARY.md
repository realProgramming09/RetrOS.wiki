# **THE SYSCALL LIBRARY**

### RetrOS doen not have many syscall available, but they are enough to get a pleasant user experience. 
### In this article, I will explain hot to use them, what are their parameters and how do they work. 
### The syscall function is defined as `syscall(uint32_t eax, uint32_t ebx, uint32_t ecx, uint32_t edx)` in `kernel/kernelAPI.h`. 
### It's called via the **int 0x30**. 
### Look at the source code to understand


## SYSCALL 0: MALLOC
#### Allocates _ebx_ bytes on RAM, returning the pointer in _eax_
`void* ptr = malloc(size)` -> `syscall(SYSCALL_MALLOC, size, NULL, NULL)`

## SYSCALL 1: FREE
#### Frees the pointer in _ebx_.
`free(ptr)` -> `syscall(SYSCALL_FREE, ptr, NULL, NULL)`

## SYSCALL 2: REALLOC
#### Reallocs the pointer in _ebx_ to _ecx_ bytes
`realloc(ptr, size)` -> `syscall(SYSCALL_REALLOC, ptr, size, NULL)`

## SYSCALL 3: PRINT
#### Prints the char* in _ebx_ directly. The format should be handled by the user.
`printf(string)` -> `syscall(SYSCALL_PRINT, string, size, NULL)`

## SYSCALL 4: GETCHAR
#### Gets a single char from keyboard and copies it into _eax_
`char c = getchar()` -> `syscall(SYSCALL_GETCHAR, NULL, NULL, NULL)`

## SYSCALL 5: SCAN
#### Receives a buffer in _ebx_, its size in _ecx_ and stores in the buffer a string from keyboard
`scanf("%s", buffer)` -> `syscall(SYSCALL_SCAN, buffer, bufferSize, NULL)`

## SYSCALL 6: OPEN
#### Opens a file of path _ebx_. Stores in _eax_ a pointer to file's contents on RAM, in _ebx_ the file's size and in _ecx_ its path. 
`FILE* file = open(path)` -> `syscall(SYSCALL_OPEN, path, NULL, NULL)` (now in _ebx_ is path, in _ecx_ file->contents and in _edx_ file->size)

## SYSCALL 7: WRITE
#### Writes a buffer stored in _ecx_ and size _edx_ into a file of path _ebx_
'flushFile(file)' -> `syscall(SYSCALL_WRITE, file->path, file->contents, file->size)`

## SYSCALL 8: EXIT
#### I don't know to implement this yet...

## SYSCALL 9: WRITECOM
#### Sends a buffer stored in _ebx_ of size _ecx_ via serial port 1 (for now)
`sendCOM(COM1, buffer, size)` -> `syscall(SYSCALL_WRITECOM, buffer, size, NULL)`