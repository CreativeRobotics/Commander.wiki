```c++
void setEndOfLineChar(char eol)
```

Set the character used to mark the end of a command line. By default this is the newline character.

When commander is reading a stream, it will fill up its buffer until it encounters this character, then it will attempt to process the buffer and handle any commands found there.