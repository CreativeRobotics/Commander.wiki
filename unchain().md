```c++
void unchain()
```

Instructs Commander to break the current command chaining.

This should be used at the end of any command handler when autoChain is enabled if chaining is should is not desired for this specific user defined command.