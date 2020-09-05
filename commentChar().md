```c++
Commander& commentChar(char cmtChar)
char commentChar()
```

Set or get the character used to mark the start of a comment. By default this is the '#' character.

Commander will not look for a command in any lines that begin with this character so they are effectively ignored.

If command chaining is used, the comment character will break the chain.