# RetrOS supports FAT32 as filesystem. 

It does not support LFN entries: a name longer than 8+3 will generate an error. 

It's defined in `kernel/drivers/files.c`. 

The driver defines three structures: `File_t`, `Folder_t` and `DirectoryEntry_t`. The first two are software semplifications and abstraction of the third, which is a 1:1 representation of how the files are actually stored on disk. 

As of 0.0.1-build 3, multi-cluster files are **not supported** . Max file size is 32KB. 

The filesystem driver is divided in 3 parts:
1. **Internal part**: internal functions that communicate directly with the disk driver and that abstract and simplify repetive tasks (such as path parsing). 
2. **Main functions**: `new`, `open`, `rename`, `delete`. Handle most of the work. Rely on the internal functions to avoid code repetition. 
3. **User functions**: all the functions defined in `kernel/files.h`. They are often just a wrapper for the main functions. 

Trivia 1: the filesystem **does not pad names with spaces, but with 0s**. For example, `file.txt` is stored as  `"file\0\0\0.text"`and not as `"file   .text"`. This small difference makes it impossible to mount correclty the drive and modify it via Windows/Linux, as the added files are there but are unreadable from RetrOS. 

Trivia 2: the OS's files are **OUTSIDE** the filesystem. They are instead located in the 96 reserved sectors before the FAT. That's why my OS would be invulnerable to a 'rm -rf /' because the OS would remain untouched, but your files won't. You can't corrupt the OS via the shell alone. 


