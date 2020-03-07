```c++
void chain()
```

Instructs Commander to reload any unprocessed payload as a new command line for processing on the next call to update()

This should be used at the end of any command handler if chaining is required only for specific user defined commands.