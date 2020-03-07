```c++
attachCommands(const commandList_t \*commands, uint32_t size)
```

Attach a command list to a Commander object. The size variable must be obtained from the command list using the size(commandList) function.

Example:

```c++
cmd.attachCommands(commandList, sizeof(commandList));
```