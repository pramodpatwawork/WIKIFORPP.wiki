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
* yield is used inside switch statement to return a specific value from switch block statement

```
var name = switch (fish) {
case 1 -> "Goldfish";
case 2 -> { yield "Trout"; } // yield is like return statement and returning specific value Trout
case 3 -> {
if (length> 10) yield "Blobfish";
else yield "Green";  // will throw compilation error if in any case will will not be return from block
}
case 4 -> {
throw new RuntimeException("Unsupported value"); // either return value or throw exception
}
default -> "Swordfish";
};
```

* Matching based on condition, also retu
```
String getTrainer(Number height) {
        return switch (height) {
            case Integer i when i > 10 -> "Joseph";
            case Integer i -> "Daniel";
            case Double num when num <= 15.5 -> "Peter";
            case Double num -> "Kelly";
            case Number num -> "Ralph";
        };
    }
```

### Checkig empty v/s blank

* blank consider whitespaces as well, like string " " will be considered as blank but will not be considered as empty.

### String pool Intern

```
public String intern()


var name = "Hello World";
var name2 = new String("Hello World").intern(); // intern will initialize new string literal only if not avaialble in sting pool 
System.out.println(name == name2); // true (name 2 will refer same string as name and will not initialize new string)

```

### Sealed Class

* sealed: Indicates that a class or interface may only be extended/implemented by named classes or interfaces 
* permits: Used with the sealed keyword to list the classes and interfaces allowed
* non-sealed: Applied to a class or interface that extends a sealed class, indicating that it can be extended by unspecified classes

```
public abstract sealed class Mammal permits Wolf {} // will not compile if Wolf will not extend this sealed class

public final class Wolf extends Mammal {} // extended class either should be final

public non-sealed class Wolf extends Mammal {} // or should be non-sealed 

public sealed class Wolf extends Mammal permits XYZ {} // or again should be sealed else both parrent and extended class will not get compiled

```
* Sealed classes must be declared in the same package or named module as their direct subclasses.
* Interface can extend Sealed Interface and either can be declared as non-sealed and required to be declared as sealed.


### Record
* Record is immutable class

```
public record RecordDemo(int numberEggs, String name) {
    public RecordDemo(int numberEggs, String name) { // constructor is optional
        if (numberEggs < 0) throw new IllegalArgumentException();
        this.numberEggs = numberEggs; // will throw error if initialization line will not be there as parameters are final
        this.name = name;
    }
}
```
```
public record Crane(int numberEggs, String name) {
 public Crane { // with no parameters
  name = name.substring(0, 1).toUpperCase()  // this.name will give compilation error, this is allowed if parameters will be present in constructor
 }
}
```

```
public record Book(String isbn, String title, String author, double price, int publicationYear, double rating, int salesCount, String genre) {}

 Book book = new Book("978-0321765723", "The Lord of the Rings", "J.R.R. Tolkien", 22.99, 1954, 4.5, 1500, "Fantasy");
 String auther= book.auther()
```

#### Generics
* <?> - Unbounded wildcards
* <? extends T> - upper bounded
* <? super T> - lower bounded - 
```
List<String> x2 = new ArrayList<>();
List<?> x1 = new ArrayList<>();
x1 = x2; // will work 
x1.add("abc") // will not compile as readonly list
x2=x1 // will not compile as unbounded generics cannot be assigned to anything but only can be read.
```
```
List<String> strings = new ArrayList<String>();
strings.add("tweet");

List<Object> objects = new ArrayList<Object>(strings);
addSound(strings);
addSound(objects)

static void addSound(list) {
list.add("quack");  // <? extends Object> will not compile as immutable list, <? super String> will work as it make sure added value must be an String or Subtype of String
}
```
```
List<? super IOException> exceptions = new ArrayList<Exception>();  // lower bounded - anything but IOException, Either should be IOEXception or subclass of IOException
exceptions.add(new Exception()); // DOES NOT COMPILE
exceptions.add(new IOException()); // allows adding IOException
exceptions.add(new FileNotFoundException()); // allow adding subclass
```

#### Exception

* Finally block will executed always, whether try or catch both block will throw exception
* If return statement will be written in try, catch and finally all 3 then finally value will get returned.
* Only one situation when finally will not get executed is when someone will write system.exit(0) in try block.
* Try with resource will manage closing resource of class which will extend Autoclosable and in case of custom class close method must be override.
* Scope of resources initialized in try with resource block will only be inside try block, variables can not be accessed in catch and finally block.
* If multiple exception will be thrown by program from multiple blocks then exception message will only print primary exception message. to print other exception thrown Supressed method requires to be called. bellow is example to call suppressed exception.
```
for (Throwable t: e.getSuppressed())
 System.out.println("Suppressed:"+t.getMessage()); 
}
``` 

#### Date Time & locale 
* set timezone
```
        Date now = new Date();
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        // Set timezone to UTC
        sdf.setTimeZone(TimeZone.getTimeZone("UTC"));
        
        // Format the Date into a UTC string
        String utcTime = sdf.format(now);
```
* initialize locale
```
Locale l1 = new Locale.Builder()
.setLanguage("en")
.setRegion("US")
.build();

```
* Setting default locale
```
Locale locale = Locale.of("fr");
Locale.setDefault(locale);
```
* Loading and use resource bundle based on locale
```
Zoo_en.properties
hello=Hello
open=The zoo is open

Zoo_fr.properties
hello=Bonjour
open=Le zoo est ouvert

var rb = ResourceBundle.getBundle("Zoo", locale);
System.out.println(rb.getString("hello") + ", " + rb.getString("open"));

```

#### Module

* module-info.java (requires on root of a module)
```
// module-info.java
module zoo.tours.reservations {
exports zoo.tours.reservations; 
requires zoo.tours.api; 
uses zoo.tours.api.Tour;  
opens zoo.animal.talks.media to zoo.staff; 
requires transitive zoo.animal.feeding; 
exports package to module;
}

open module zoo.animal.talks {
}



```

| Directive | Description |
|-----------|-------------|
| `exports package;` | Makes package available outside module |
| `exports package to module;` | Makes package available outside module (to specific module) |
| `requires module;` | Specifies another module as dependency |
| `requires transitive module;` | Specifies another module as dependency (transitive) |
| `opens package;` | Allows package to be used with reflection |
| `opens package to module;` | Allows package to be used with reflection (to specific module) |
| `provides serviceInterface with implName;` | Makes service available, class implementation can be loaded with ServiceLoader |
| `uses serviceInterface;` | References service |

```
ServiceLoader<Tour> loader = ServiceLoader.load(serviceInterface.class);
for (serviceInterface ser : loader)
  // get list of all implementations of service interface
}
```

#### Thread & Concurrency

```
var builder = Thread.ofPlatform();
Thread thread = builder.start(runnable);

var builder = Thread.ofVirtual();
Thread thread = builder.start(runnable);

```

```
try (ExecutorService service =
Executors.newSingleThreadExecutor()) {
System.out.println("begin");
service.execute(printInventory);
service.execute(printRecords);
System.out.println("end");
}

ExecutorService service = Executors.newVirtualThreadPerTaskExecutor()
```

```
synchronized(this) { // synchronize instance method of class
System.out.print("La la la!");
}

static void dance() { // synchronize static method of class 
synchronized(SheepManager.class) {
System.out.print("Time to dance!");
}
}

static synchronized void dance() { // synchroizing directly method
System.out.print("Time to dance!");
}

```

* ReentrantLock : Ability to request a lock without blocking.

```
// Implementation #2 with a Lock
var myLock = new ReentrantLock();
try {
myLock.lock();
// Protected code
} finally {
myLock.unlock();
}

myLock.tryLock() // Requests lock and returns immediately. Returns boolean indicating whether lock was successfully acquired.

myLock.tryLock(long timeout, TimeUnit unit) // will wait till timeout to acquire lock.

lock.writeLock().lock(); // will give read lock
lock.readLock().lock(); // will give write lock


System.out.println(myLock.getReadLockCount()); // will check on that moment how many read lock are applied on resource

System.out.println(myLock.isWriteLocked()); // return true is lock is acquired by another thread
```