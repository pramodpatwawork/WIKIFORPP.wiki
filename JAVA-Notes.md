### VAR
* var can be used to define type of local variable

```
public class Zoo {
var name = "Hello"; // Will not compile as instance variable can not be declared as var
public void whatTypeAmI() {
var name = "Hello"; // will work fine
}
}
```