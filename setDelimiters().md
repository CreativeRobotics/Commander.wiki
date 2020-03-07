```c++
void setDelimiters(String myDelims)
```

Set the delimiters that are used to mark spaces between items in the payload, and the end of a command.

The argument is a String object.

By default the delimiters are:

* = (equals)
* \ (back slash)
* / (forward slash)
* , (comma)
* : (Colon)
* | (OR)
* SPACE
* TAB

Example: Set delimiters to bracket characters and space

```c++
String delims = " []{}()";

cmd.setDelimiters(delims);
```