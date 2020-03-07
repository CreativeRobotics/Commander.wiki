```c++
bool getString(String &myString)
```

Copy the next item in the payload into the myString object. If the attempt was successful myString will be updated, and the method will return true.

If there are multiple items in the payload, repeated calls to this method will return each item in turn until there are no more items and the method returns false.

example: Single item

```c++
String myStr = "";
if(cmd.getString(myStr)){
  cmd.print("Success, my String is: ");
  cmd.println(myStr);
}
```

example: Read and print every single item

```c++
String myStr = "";
while(cmd.getString(myStr)){
  cmd.print("Success, my String is: ");
  cmd.println(myStr);
}
```