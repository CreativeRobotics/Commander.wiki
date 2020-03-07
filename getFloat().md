```c++
bool getFloat(float &myFloat)
```

Try and convert the next item in the payload into a float. If the attempt was sucesfull the result will be written to the myFloat variable, and the method will return true.

example:

```c++
int myFloat;
if(cmd.getFloat(myFloat)){
  cmd.print("Success, my float is: ");
  cmd.println(myFloat);
}
```