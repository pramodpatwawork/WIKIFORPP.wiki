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

### Enhanced Switch Case
* New operator -> is added that will enable switch to return value, break is not required with new expression if you will try to use it will throw comilation error 

```
String getAnimal(int type) {
return switch (type) { // now switch can return choice, earlier you have to assign variable and assigned variable return out side of switch
case 0 -> "Lion";
case 1 -> "Elephant";
case 2, 3 -> "Alligator"; // multuple cases can have same values
case 4 -> "Crane";
default -> "Unknown";
};
}
```

* Bellow expression is using old syntex so can return value, you can match String case and can use break statement, if you will try to assign expression to value statement will throw exception "switch expression does not have any result expressions"

```
switch (name) { // Switch statement
case "Sancha": System.out.print(1); break;
case "Jacob", "Jake": System.out.print(2); break;
default: System.out.print(999); break;
}
```

* Bellow will match string and can return value
```
System.out.println(switch (name) { // Switch expression
case "Sancha" -> 1;
case "Jacob", "Jake" -> 2;
default -> 999;
});
```
* you can not add both -> and : in same switch statement else it will give compilation error
* Switch does also support ENUM to match case
