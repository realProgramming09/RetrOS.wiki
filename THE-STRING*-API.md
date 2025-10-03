# RetrOS simplifies string handling via a String* API. 

The library is defined in `kernel/API/string.c`

The library is used in the shell for command evaluation, in higher-level functions of the filesystem for path-parsing. 

The library is divided in 3 parts:
1. **Old-school functions**: functions made to work with char* such as those defined in standard `<string.h>`
2. **Hybrid functions**: functions that bridge between char* and String*, such as `copyImmediate`, `compareImmediate`, etc.
3. **New functions**: functions that only work with String* and make them powerful and versatile. 

The library also defines a `StringArray` structure that acts as an array of String*. Is the result of `split` and `splitQuotes` functions. The second treates everything inside double quotes as an indivisible token. Useful for functions like `echo "hello world"`, where "hello world" should not be separated. 

Trivia: due to internal fragmentation, a StringArray* made of "Hello", "World!" takes up **6 segments** (768 B!) instead of less than 60B.   