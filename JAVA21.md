### Lambda expression

| Lambda Expression | Number |
|---|---|
| () -> true | 0 |
| x -> x.startsWith("test") | 1 |
| (String x) -> x.startsWith("test") | 1 |
| (x, y) -> { return x.startsWith("test"); } | 2 |
| (String x, String y) -> x.startsWith("test") | 2 |

* Lambda can not be assigned to VAR as context of VAR and lambda is unknown

### Functional interface
A functional interface is an interface that contains a single abstract method (SAM)
```
@FunctionalInterface // CORRECT
public interface Sprint {
public void sprint(int speed);
}

public interface Sprint { // CORRECT
public void sprint(int speed);
} 

@FunctionalInterface // DOES NOT COMPILE
public interface Dance {
void move();
void rest();
}

public interface Dash extends Sprint {} // Valid functional interface as Abstract method inherited from Sprint
public interface Skip extends Sprint { // is not a valid functional interface as will have two abstract method
void skip();
}
public interface Sleep { // No abstract method 
private void snore() {}
default int getZzz() { return 1; }
}
public interface Climb {  // reach is abstract method so it will be a functional interface
void reach();
default void fall() {}
static int getBackUp() { return 100; }
private static boolean checkHeight() { return true; }
}
```