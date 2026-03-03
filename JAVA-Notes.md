### VAR
* var can be used to define type of local variable

```
public class Zoo {
var name = "Hello"; // Will not compile as instance variable can not be declared as var
public void whatTypeAmI() {
var name = "Hello"; // will work fine
var answer; compilation error as var required assigning value at declaration.
var abc = null // can not assign null to type var
var xxx, yyy = 3; // compilation error as multiple variable can not be initialized with var 

public int add(var a, var b) { // DOES NOT COMPILE as var can only be used as local variable and not as method parameter
return a + b;
}

}
}
```