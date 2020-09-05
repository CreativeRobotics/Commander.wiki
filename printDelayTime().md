```c++
Commander& printDelayTime(uint8_t dTime)
uint8_t printDelayTime()
```

Set or get the delay value in milliseconds for print methods. When enabled, a delay will be inserted after println() methods are called.

This can be used when printing to stream objects where a large amount of data may cause buffering problems.