## Lambda and Functional Interface
### Lambda expression

| Lambda Expression | Number |
|---|---|
| () -> true | 0 |
| x -> x.startsWith("test") | 1 |
| (String x) -> x.startsWith("test") | 1 |
| (x, y) -> { return x.startsWith("test"); } | 2 |
| (String x, String y) -> x.startsWith("test") | 2 |

* Lambda can not be assigned to VAR as context of VAR and lambda is unknown (ignore as required further study)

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

public interface Soar { // not a valid functional inteface as no class or interface can count object class method as abstract method
abstract String toString();
}

public interface Dive { // valid functional interface as only dive will be considered as abstract method 
String toString();
public boolean equals(Object o);
public abstract int hashCode();
public void dive();
}

public interface Hibernate { // not a valid functional interface as equals method will not be considered as object class method, as it takes Hibernate class as object instead of Object, so count of abstract method will be 2
String toString();
public boolean equals(Hibernate o);
public abstract int hashCode();
public void rest();
}
```

### Method Reference

```
interface LearnToSpeak {
    void speak(String sound);
}

class Duckling {
    public static void makeSound(String sound) {
        //LearnToSpeak learner = s -> System.out.println(s);
        LearnToSpeak learner = System.out::println;
        learner.speak(sound);
        //DuckHelper.teacher(sound, learner);
    }
}

```
There are four formats for method references.
* static methods
```
interface Converter {
// type of math round will be taken from bellow methods's parameter type
long round(double num);
}

Converter methodRef = Math::round;
Converter lambda = x -> Math.round(x);

System.out.println(methodRef.round(100.1));
```

* Instance methods on a particular object
```
interface StringStart {
boolean beginningCheck(String prefix);
}

var str = "Zoo";
StringStart methodRef = str::startsWith;
StringStart stringStart = s -> str.startsWith(s);
System.out.println(methodRef.beginningCheck("Hello, World!"));
System.out.println(stringStart.beginningCheck("Hello World"));
```
* Bellow can be achieved  through lambda but can not be achieved using method reference
```
interface StringChecker {
    boolean beginningCheck();
}

  StringChecker lambda = () -> str.startsWith("Zoo"); // will work
        StringChecker methodRef1 = str::startsWith("Zoo"); // Compilation error
        StringChecker methodRef2 = str::startsWith; // compilation error
```
* Instance methods on a parameter to be determined at runtime
```
interface StringParameterChecker {
boolean check(String text);
}
StringParameterChecker methodRef = String::isEmpty;
```
* Constructors

```
interface EmptyStringCreator {
String create();
}
EmptyStringCreator methodRef = String::new;
methodRef.create()

```

* Static method reference With two parameters
```
StringTwoParameterChecker methodRef = String::startsWith;
StringTwoParameterChecker lambda = (s, p) -> s.startsWith(p);
System.out.println(methodRef.check("Zoo", "A")); // false

```
### Built-in functional interface 

| Functional Interface | Return Type | Method Name | # of Parameters |
|---|---|---|---|
| Supplier<T> | T | get() | 0 |
| Consumer<T> | void | accept(T) | 1 (T) |
| BiConsumer<T, U> | void | accept(T,U) | 2 (T, U) |
| Predicate<T> | boolean | test(T) | 1 (T) |
| BiPredicate<T, U> | boolean | test(T,U) | 2 (T, U) |
| Function<T, R> | R | apply(T) | 1 (T) |
| BiFunction<T, U, R> | R | apply(T,U) | 2 (T, U) |
| UnaryOperator<T> | T | apply(T) | 1 (T) |
| BinaryOperator<T> | T | apply(T,T) | 2 (T, T) |



#### Supplier 
* A Supplier is used when you want to generate or supply values without taking any input. 
```
@FunctionalInterface
public interface Supplier<T> {
T get();
}
Supplier<LocalDate> s2 = () -> LocalDate.now()
LocalDate d2 = s2.get()
System.out.println(d2);  // 2025-02-20
```

#### Consumer and Bi Consumer
* You use a Consumer when you want to do something with a parameter but not return anything. BiConsumer does the same thing, except that it takes two parameters
```
@FunctionalInterface
public interface Consumer<T> {
void accept(T t);
// omitted default method
}
Consumer<String> c2 = x -> System.out.println(x)
c2.accept("Annie"); // Annie

@FunctionalInterface
public interface BiConsumer<T, U> {
void accept(T t, U u);
// omitted default method
}
BiConsumer<String, Integer> b2 = (k, v) -> map.put(k, v)
var map = new HashMap<String, Integer>();
b2.accept("chick", 1);
```

#### Predicate and BiPredicate
* Predicate is often used when filtering or matching. Both are common operations. A BiPredicate is just like a Predicate, except that it takes two parameters instead of one
```
@FunctionalInterface
public interface Predicate<T> {
boolean test(T t);
// omitted default and static methods
}
Predicate<String> p2 = x -> x.isEmpty()
System.out.println(p2.test(""));  // true

@FunctionalInterface
public interface BiPredicate<T, U> {
boolean test(T t, U u);
// omitted default methods
}
BiPredicate<String, String> b2 =(string, prefix) -> string.startsWith(prefix)
System.out.println(b2.test("pramod", "pra")); // true

```

#### Function and BiFunction
* A Function is responsible for turning one parameter into a value of a potentially different type and returning it. Similarly, a BiFunction is responsible for turning two parameters into a value and returning it

```
@FunctionalInterface
public interface Function<T, R> {
R apply(T t);
// omitted default and static methods
}
Function<String, Integer> f2 = x -> x.length();
System.out.println(f2.apply("cluck"));  // 5

@FunctionalInterface
public interface BiFunction<T, U, R> {
R apply(T t, U u);
// omitted default method
}
BiFunction<String, String, String> b2 = (string, toAdd) -> string.concat(toAdd);
System.out.println(b2.apply("baby ", "pp"));  // baby pp

```
#### UnaryOperator and BinaryOperator 
* UnaryOperator and BinaryOperator are special cases of a Function. They require all type parameters to be the same type. A UnaryOperator transforms its value into one of the same types

```
@FunctionalInterface
public interface UnaryOperator<T> extends Function<T, T> { 
// omitted static method
}
UnaryOperator<String> u2 = x -> x.toUpperCase();

@FunctionalInterface
public interface BinaryOperator<T> extends BiFunction<T, T, T> 
{
// omitted static methods 
}
BinaryOperator<String> b2 = (string, toAdd) ->  string.concat(toAdd);
```

### Functional Interface Chaining 

* Methods/Operations can be used to combine results of two or more functional interface 

| Interface | Instance Method | Method Parameters | Method name | Return Type |
|-----------|-----------------|-------------------|-------------|-------------|
| Consumer | Consumer | andThen() | andThen() | Consumer |
| Function | Function | compose() | compose() | Function |
| Function | Function | andThen() | andThen() | Function |
| Predicate | Predicate | and() | and() | Predicate |
| Predicate | Predicate | negate() | negate() | Predicate |
| Predicate | Predicate | or() | or() | Predicate |

* Predicate
```
Predicate<Integer> greaterThan10 = i -> i > 10;
Predicate<Integer> lessThan20 = i -> i < 20;
boolean result = greaterThan10.and(lessThan20).test(15); // true
boolean negatedResult = greaterThan10.and(lessThan20).negate().test(15); // false
System.out.println(result); // true
System.out.println(negatedResult); // false
```
* Consumer
```
Consumer<String> c1 = x -> System.out.print("1: " + x);
Consumer<String> c2 = x -> System.out.print(",2: " + x);
Consumer<String> combined = c1.andThen(c2);
combined.accept("Annie");  // 1: Annie,2: Annie

```
* Function
```
Function<Integer, Integer> before = x -> x + 1;
Function<Integer, Integer> after = x -> x * 2;
Function<Integer, Integer> combined = after.compose(before); // compose apply before first and then after f.compose(g) -> apply g before f
Function<Integer, Integer> combined1 = before.andThen(after); // f.andThen(g) -> apply f before g
System.out.println(combined.apply(3));   // 8

```

### Functional interfaces for primitive types

| Functional Interfaces | Return Type | Single Abstract Method | # of Parameters |
|---|---|---|---|
| DoubleSupplier | double | getAsDouble | 0 |
| IntSupplier | int | getAsInt | 0 |
| LongSupplier | long | getAsLong | 0 |
| DoubleConsumer | void | accept | 1 (double) |
| IntConsumer | void | accept | 1 (int) |
| LongConsumer | void | accept | 1 (long) |
| DoublePredicate | boolean | test | 1 (double) |
| IntPredicate | boolean | test | 1 (int) |
| LongPredicate | boolean | test | 1 (long) |
| DoubleFunction<R> | R | apply | 1 (double) |
| IntFunction<R> | R | apply | 1 (int) |
| LongFunction<R> | R | apply | 1 (long) |
| DoubleUnaryOperator | double | applyAsDouble | 1 (double) |
| IntUnaryOperator | int | applyAsInt | 1 (int) |
| LongUnaryOperator | long | applyAsLong | 1 (long) |
| DoubleBinaryOperator | double | applyAsDouble | 2 (double, double) |
| IntBinaryOperator | int | applyAsInt | 2 (int, int) |
| LongBinaryOperator | long | applyAsLong | 2 (long, long) |


### Use cases while passing arguments to lambda

* Valid cases

```
Predicate<String> p = x -> true; // Correct x will be considered as type String
Predicate<String> p = (var x) -> true; // Correct x will be type String
Predicate<String> p = (String x) -> true; // Correct as x is explicitly declared

// Correct as consumer is of type Integer
public void whatAmI() {
consume((var x) -> System.out.print(x), 123);
}
public void consume(Consumer<Integer> c, int num) {
c.accept(num);
}
///
// Correct as x and y will be of type List which is Integer
public void counts(List<Integer> list) {
list.sort((var x, var y) -> x.compareTo(y));
}

// Valid we can declare arguments as final as well as can specify any annotation

public void counts(List<Integer> list) {
list.sort((final var x, @Deprecated var y) -> 
x.compareTo(y));
}
```
* Invalid cases
```
(var x, y) -> "Hello" // DOES NOT COMPILE, required var to remove from first argument, you should be consistent with type declaration
(var x, Integer y) -> true  // DOES NOT COMPILE, either use var or type
(String x, var y, Integer z) -> true   // DOES NOT COMPILE, either use var or type
(Integer x, y) -> "goodbye" // DOES NOT COMPIL, either declare type of all args or no for anyone
```
* Local variable invalid cases 

```
(a, b) -> { int a = 0; return 5; }     // DOES NOT COMPILE, as parameter variable cannot be redeclared as local variable


public void variables(int a) {
        int b = 1;
        Predicate<Integer> p1 = a -> { // Does not compile as method parameter cannot be reuses as lambda parameter
            int b = 0; // does not compile as method local varaible can not be redeclared as lambda local variable
            int c = 0;
            return b == c; 
        } // does not compile as required ";" at the end of statement 
    }
```

* Rules for accessing a variable from a lambda body inside a method

| Variable Type | Rule |
|---|---|
| Instance variable | Allowed |
| Static variable | Allowed |
| Local variable | Allowed if final or effectively final |
| Method parameter | Allowed if final or effectively final |
| Lambda parameter | Allowed |

## Optional

### Initialization
```
Optional.empty() // initialize with empty or null

Optional.of(value/expression) 
// creating optional of a value of expression i.e.  Optional.of((double) sum / scores.length), method will throw exception if initialized with null i.e Optional.of(null) -> will throw java.lang.NullPointerException

Optional o = (value == null) ? Optional.empty() : Optional.of(value) // cab be replaced with bellow factory method
|
Optional o = Optional.ofNullable(value) // will not throw null pointer if will be initialized with null value
 
```
### Usage Methods 

| Method | When Optional is empty | When Optional contains value |
|--------|----------------------|------------------------------|
| `get()` | Throws exception | Returns value |
| `ifPresent(Consumer c)` | Does nothing | Calls Consumer with value |
| `isPresent()` | Returns false | Returns true |
| `orElse(T other)` | Returns other parameter | Returns value |
| `orElseThrow()` | Throws NoSuchElementException | Returns value |
| `orElseGet(Supplier s)` | Returns result of calling Supplier | Returns value |
| `orElseThrow(Supplier s)` | Throws exception created by calling Supplier | Returns value |

## Streams
A stream in Java is a sequence of data. A stream pipeline consists of the operations that run on a stream to produce a result

* Source: Where the stream comes from.
* Intermediate operations: Transforms the stream into another one. There can be as few or as many intermediate operations as you’d like. Since streams use lazy evaluation, the intermediate operations do not run until the terminal operation runs.
* Terminal operation: Produces a result. Since streams can be used only once, the stream is no longer valid after a terminal operation completes

### Intermediate vs. terminal operations

| Characteristic | Intermediate operation | Terminal operation |
|---|---|---|
| Required part of useful pipeline? | No | Yes |
| Can exist multiple times in pipeline? | Yes | No |
| Return type is stream type? | Yes | No |
| Executed upon method call? | No | Yes |
| Stream valid after call? | Yes | No |

### Creating Stream or Source Methods

| Method | Finite or infinite? | Notes | Example |
|--------|-------------------|-------|------|
| `Stream.empty()` | Finite | Creates Stream with zero elements. |Stream<String> empty = Stream.empty();|
| `Stream.of(varargs)` | Finite | Creates Stream with elements listed. | Stream<Integer> fromArray = Stream.of(1, 2, 3); |
| `coll.stream()` | Finite | Creates Stream from Collection. | Stream<String> fromList = list.stream(); |
| `coll.parallelStream()` | Finite | Creates Stream from Collection where the stream can run in parallel. | Stream<String> fromListParallel = list.parallelStream(); |
| `Stream.generate(supplier)` | Infinite | Creates Stream by calling Supplier for each element upon request. | Stream<Double> randoms = Stream.generate(Math::random); |
| `Stream.iterate(seed, unaryOperator)` | Infinite | Creates Stream by using seed for first element and then calling UnaryOperator for each subsequent element upon request. |  Stream<Integer> oddNumbers = Stream.iterate(1, n -> n + 2); |
| `Stream.iterate(seed, predicate, unaryOperator)` | Finite or infinite | Creates Stream by using seed for first element and then calling UnaryOperator for each subsequent element upon request. Stops if Predicate returns false. |  Stream<Integer> oddNumbers = Stream.iterate(1, n -> n < 15, n -> n + 2); |

### Terminal Methods

#### Count
```
Stream<String> s = Stream.of("monkey", "gorilla", "bonobo");
System.out.println(s.count()); // 3

```

#### Min and Max

```
public Optional<T> min(Comparator<? super T> comparator)
public Optional<T> max(Comparator<? super T> comparator)

Stream<String> s = Stream.of("monkey", "ape", "bonobo");
min.ifPresent(System.out::println); // ape

Optional<String> min = s.min((s1, s2) -> s1.length() - s2.length()); // comparator inside will sort stream of String in ascending order and logic will pick top one from the list, if list will be sort in descending order i.e. s2.length() > s1.length() then min value will be changed to monkey the bottom one in list

//same logic will be applied for max as well 
```

#### findAny(), findFirst()

```
Stream<String> s = Stream.of("monkey", "gorilla", "bonobo");
Stream<String> infinite = Stream.generate(() -> "chimp"); --> infinite stream
s.findFirst().ifPresent(System.out::println); // monkey
infinite.findAny().ifPresent(System.out::println); // chimp --> will terminate infinite stream
```

#### Match functions

```
public boolean anyMatch(Predicate <? super T> predicate)
public boolean allMatch(Predicate <? super T> predicate)
public boolean noneMatch(Predicate <? super T> predicate)

// Examples
var list = List.of("monkey", "2", "chimp");
Predicate<String> pred = x -> Character.isLetter(x.charAt(0));

System.out.println(list.stream().anyMatch(pred)); // true - does any of the element of list matches predicate condition?
System.out.println(list.stream().allMatch(pred)); // false - does all of the elements of the list matches predicate contition?
System.out.println(list.stream().noneMatch(pred)); // false - does none of the element of list matches predicate condition?

```
#### forEach

```
public void forEach(Consumer<? super T> action) 

Stream<String> s = Stream.of("Monkey", "Gorilla", "Bonobo");
// s.forEach(x-> System.out.print(x));
s.forEach(System.out::print); //MonkeyGorillaBonobo

// it is not same as traditional forEach "for(String car: carArray)" but terminal operation for stream
Stream<Integer> s = Stream.of(1);
for (Integer i : s) {} // DOES NOT COMPILE

```

#### Reduce
* perform aggregation on stream.
````
public T reduce(T identity, BinaryOperator<T> accumulator)

identity : initial value will be used in accumulator, in bellow example "" is used as initial value to concat string

Stream<String> stream = Stream.of("w", "o", "l", "f");
String word = stream.reduce("", String::concat);
System.out.println(word); // wolf

public Optional<T> reduce(BinaryOperator<T> accumulator) // this function is without initial value/identity so could be empty/null as it is optional.

public <U> U reduce(U identity,BiFunction<U,? super T,U> accumulator,BinaryOperator<U> combiner) 
* Second parameter is accumelator which accept second parameter of diffrent type transform and return result for accumelation
* Third paramter does nothing for stream but works for parrallel stream to combine subtotal.
List<String> strArrayList = Arrays.asList("w", "o", "l", "f!");
Stream<String> stream1  = strArrayList.parallelStream();
int length = stream1.reduce(0, (i, s) -> i+s.length(), (a, b) -> a+b);
System.out.println(length); // 5

````

#### Collecting
* The collect() method is a special type of reduction called a mutable reduction
public <R> R collect(Supplier<R> supplier,BiConsumer<R, ? super T> accumulator,BiConsumer<R, R> combiner)

```
Stream<String> stream = Stream.of("w", "o", "l", "f");
StringBuilder word = stream.collect(
StringBuilder::new, // genrating string builder using supplier
StringBuilder::append, // mutable append using consumer 
StringBuilder::append); // appending intermediate results in case of parrallel stream

// using Collectors
collect(Collector<? super T,A,R> collector)

Stream<String> stream = Stream.of("w", "o", "l", "f");
TreeSet<String> set =
stream.collect(Collectors.toCollection(TreeSet::new));
System.out.println(set); // [f, l, o, w]
```

### Intermediate Operations

#### Filtering

```
public Stream<T> filter(Predicate<? super T> predicate)

Stream<String> s = Stream.of("monkey", "gorilla", "bonobo");
s.filter(x -> x.startsWith("m"))
.forEach(System.out::print); // monkey

```
#### Disctinct (remove duplicate)

```
Stream<String> s = Stream.of("duck", "duck", "duck", "goose");
s.distinct().forEach(System.out::print); // duckgoose

``` 
#### limit and skip (restrict stream)

```
Stream<Integer> s = Stream.iterate(1, n -> n + 1); // infinite stream
s.skip(5) // will skip first 5
.limit(2) // will limit to count 2
.forEach(System.out::print); // 67
```

#### map and flatmap

```
public <R> Stream<R> map(Function<? super T, ? extends R> mapper)

Stream<String> s = Stream.of("monkey", "gorilla", "bonobo");
s.map(String::length).forEach(System.out::print); // 676

public <R> Stream<R> flatMap(Function<? super T, ? extends Stream<? extends R>> mapper)

List<String> zero = List.of();
var one = List.of("Bonobo");
var two = List.of("Mama Gorilla", "Baby Gorilla");
Stream<List<String>> animals = Stream.of(zero, one, two);
animals.flatMap(m -> m.stream()) // flatmap will process/iterate on stream of list, and list converted to stream and returned from function
.forEach(System.out::println); // for each will be processed on stream retiurned by flatmap
Output will be for above example

"inside flatmap []
foreach : will not have anything to process and print

inside flatmap [Bonobo]
foreach will process one element
Bonobo 

inside flatmap [Mama Gorilla, Baby Gorilla]
for each output
Mama Gorilla
Baby Gorilla
```
* flatMap vs map, technical difference is flatmap return Stream (return type of flatmap is Stream) of elements to process futher where map returns value of mapped element for further processing.

#### Sort

```
public Stream<T> sorted() // natural order sorting

Stream<String> s = Stream.of("brown-", "bear-");
s.sorted().forEach(System.out::print); // bear-brown-

public Stream<T> sorted(Comparator<? super T> comparator) // sorting using comparator

Stream<String> s = Stream.of("brown bear-", "grizzly-");
s.sorted(Comparator.reverseOrder()).forEach(System.out::print); // grizzly-brown bear-

```
#### Stream Debug

* The peek() method is our final intermediate operation. It is useful for debugging because it allows us to perform a stream operation without changing the stream

```
var stream = Stream.of("black bear", "brown bear", "grizzly");
public Stream<T> peek(Consumer<? super T> action)
long count = stream.filter(s -> s.startsWith("g")).peek(System.out::println).count(); // grizzly
System.out.println(count);

```

#### Stream Optimizing

```
// bellow operation will run infitely and required java process to be killed.
Stream.generate(() -> "Elsa")
.filter(n -> n.length() == 4)
.sorted()  // sorted function wait until all elements of streams or not getting processed before passing to limit, that will make it infinite processing
.limit(2)
.forEach(System.out::println);

// bellow one is correct usage
Stream.generate(() -> "Elsa")
.filter(n -> n.length() == 4)
.limit(2)
.sorted()
.forEach(System.out::println);

// bellow operatio will also run infite time as filter will never filterout any output which will not meet to limit 2

Stream.generate(() -> "Olaf Lazisson")
.filter(n -> n.length() == 4)
.limit(2)
.sorted()
.forEach(System.out::println);

```

### premitive Streams

* IntStream: Used for the primitive types int, short, byte, and char
* LongStream: Used for the primitive type long
* DoubleStream: Used for the primitive types double and float

```
IntStream intStream = IntStream.of(1, 2, 3);
OptionalDouble avg = intStream.average();
System.out.println(avg.getAsDouble()); // 2.0

DoubleStream varargs = DoubleStream.of(1.0, 1.1, 1.2);
varargs.forEach(System.out::println)



```
#### methods

| Method | Primitive Streams | Description |
|--------|-------------------|-------------|
| `average()` | IntStream, LongStream, DoubleStream | Arithmetic mean of elements |
| `boxed()` | IntStream, LongStream, DoubleStream | Stream<T> where T is wrapper class associated with primitive value |
| `max()` | IntStream, LongStream, DoubleStream | Maximum element of stream (returns OptionalInt, OptionalLong, OptionalDouble respectively) |
| `min()` | IntStream, LongStream, DoubleStream | Minimum element of stream (returns OptionalInt, OptionalLong, OptionalDouble respectively) |
| `range(int a, int b)` or `range(long a, long b)` | IntStream, LongStream | Returns primitive stream from a (inclusive) to b (exclusive) |
| `rangeClosed(int a, int b)` or `rangeClosed(long a, long b)` | IntStream, LongStream | Returns primitive stream from a (inclusive) to b (inclusive) |
| `sum()` | IntStream, LongStream, DoubleStream | Returns sum of elements in stream |
| `summaryStatistics()` | IntStream, LongStream, DoubleStream | Returns object containing numerous stream statistics such as average, min, max, etc. (IntSummaryStatistics, LongSummaryStatistics, DoubleSummaryStatistics) |

* Mapping function mapToInt, that means return type of map should be an intStream same will be true to long and double
```
Stream<String> objStream = Stream.of("penguin", "fish");
IntStream intStream = objStream.mapToInt(s -> s.length());
```
* SummaryStatistics allow to perform multiple operations on output, like min, max,sum, average in same time without getting stream invalid.

```
IntStream ints = IntStream.of(3, 5, 7, 9, 11);
        IntSummaryStatistics stats = ints.summaryStatistics();
        if (stats.getCount() == 0) throw new RuntimeException();
        System.out.println(stats.getMax());
        System.out.println(stats.`getMin());
```

#### Advance concepts
```
// Results will be 3  for bellow code snipt as stream is lazy and wll be evluated only when terminal opration will be performed
var cats = new ArrayList<String>();
cats.add("Annie");
cats.add("Ripley");
var stream = cats.stream(); // stream will not be initialized
cats.add("KC");
System.out.println(stream.count()); // Stream will be initialized here with terminal operation so list of 3 elements will be taken

```
#### Collector Methods

| Collector Method | Description | Return Value |
|---|---|---|
| `averagingDouble(ToDoubleFunction f)` | Calculates average for three core primitive types | `Double` |
| `averagingInt(ToIntFunction f)` | Calculates average for three core primitive types | `Double` |
| `averagingLong(ToLongFunction f)` | Calculates average for three core primitive types | `Double` |
| `counting()` | Counts number of elements | `Long` |
| `filtering(Predicate p, Collector c)` | Applies filter before calling downstream collector | `R` |
| `groupingBy(Function f)` | Creates map grouping by specified function with optional map type supplier and optional downstream collector of type D | `Map<K, List<T>>` |
| `groupingBy(Function f, Collector dc)` | Creates map grouping by specified function with optional map type supplier and optional downstream collector of type D | `Map<K, List<D>>` |
| `groupingBy(Function f, Supplier s, Collector dc)` | Creates map grouping by specified function with optional map type supplier and optional downstream collector of type D | `Map<K, List<D>>` |
| `joining(CharSequence cs)` | Creates single String using cs as delimiter between elements if one is specified | `String` |
| `maxBy(Comparator c)` | Finds largest/smallest elements | `Optional<T>` |
| `minBy(Comparator c)` | Finds largest/smallest elements | `Optional<T>` |
| `mapping(Function f, Collector dc)` | Adds another level of collectors | `Collector` |
| `partitioningBy(Predicate p)` | Creates map grouping by specified predicate with optional further downstream collector | `Map<Boolean, List<T>>` |
| `partitioningBy(Predicate p, Collector dc)` | Creates map grouping by specified predicate with optional further downstream collector | `Map<Boolean, List<T>>` |
| `summarizingDouble(ToDoubleFunction f)` | Calculates average, min, max, etc. | `DoubleSummaryStatistics` |
| `summarizingInt(ToIntFunction f)` | Calculates average, min, max, etc. | `IntSummaryStatistics` |
| `summarizingLong(ToLongFunction f)` | Calculates average, min, max, etc. | `LongSummaryStatistics` |
| `summingDouble(ToDoubleFunction f)` | Calculates sum for our three core primitive types | `Double` |
| `summingInt(ToIntFunction f)` | Calculates sum for our three core primitive types | `Integer` |
| `summingLong(ToLongFunction f)` | Calculates sum for our three core primitive types | `Long` |
| `teeing(Collector c1, Collector c2, BiFunction f)` | Works with results of two collectors to create new type | `R` |
| `toList()` | Creates arbitrary type of list or set | `List` |
| `toSet()` | Creates arbitrary type of list or set | `Set` |
| `toCollection(Supplier s)` | Creates Collection of specified type | `Collection` |
| `toMap(Function k, Function v)` | Creates map using functions to map keys, values, optional merge function, and optional map type supplier | `Map` |
| `toMap(Function k, Function v, BinaryOperator m)` | Creates map using functions to map keys, values, optional merge function, and optional map type supplier | `Map` |
| `toMap(Function k, Function v, BinaryOperator m, Supplier s)` | Creates map using functions to map keys, values, optional merge function, and optional map type supplier | `Map` |

##### Examples 

```
// join
var ohMy = Stream.of("lions", "tigers", "bears");
String result = ohMy.collect(Collectors.joining(", "));
System.out.println(result); // lions, tigers, bears

// average

var ohMy = Stream.of("lions", "tigers", "bears");
Double result = ohMy.collect(Collectors.averagingInt(String::length));
System.out.println(result); // 5.333333333333333

// Collect in collection
var ohMy = Stream.of("lions", "tigers", "bears");
TreeSet<String> result = ohMy
.filter(s -> s.startsWith("t"))
.collect(Collectors.toCollection(TreeSet::new));
System.out.println(result); // [tigers]
```
* immutable vs mutable list

```
//mutable using collect
Stream<String> ohMy1 = Stream.of("lions", "tigers", "bears");
List<String> mutableList = ohMy1.collect(Collectors.toList());
mutableList.add("zebras"); // No issues

// immutable when using toList directly on stream
Stream<String> ohMy2 = Stream.of("lions", "tigers", "bears");
List<String> immutableList = ohMy2.toList();
immutableList.add("zebras"); // UnsupportedOperationException

```
###### collector map opertaions

* toMap(Function k, Function v) -> first argument type Function will return key, second will return value if list will contain duplicate key then method will return IllegalStateException 
```
var ohMy = Stream.of("lions", "tigers", "bears");
Map<String, Integer> map = ohMy.collect(Collectors.toMap(s -> s, String::length));
System.out.println(map); // {lions=5, bears=5, tigers=6}
```
* toMap(Function k, Function v, BinaryOperator m) -> will work same as above except last argument BinaryOperator which will combine values having same key
```
// program will concatinate lions and bears under same key (5)

var ohMy = Stream.of("lions", "tigers", "bears");
        Map<Integer, String> map = ohMy.collect(
                Collectors.toMap(s ->
                {
                    return  s.length();
                },s ->{
                    return  s;
                }, (s1,s2) -> {
                    return s1 + ";" + s2;
                }

                )); // output: {5=lions;bears, 6=tigers}
```
* toMap(Function k, Function v, BinaryOperator m, Supplier s) -> bydefault toMap returns hashmap, if you wants to change it to treeMap you can achieve it using adding supplier

```
var ohMy = Stream.of("lions", "tigers", "bears");
TreeMap<Integer, String> map = ohMy.collect(Collectors.toMap(String::length, k -> k, (s1, s2) -> s1 + "," + s2, TreeMap::new));

```
##### Grouping, Partitioning, and Mapping

###### Grouping

```
* groupingBy(Function f) -> group by keys, return hashmap of type key and list of values

Map<Integer, List<String>> map = ohMy.collect(Collectors.groupingBy(String::length));
System.out.println(map); // {5=[lions, bears], 6=[tigers]}

* groupingBy(Function f, Collector dc) -> this function add a downstream collector as last argument, by default values are collected in list that parameter allowed to change collection type, like values can be collected in Set instead of List

var ohMy = Stream.of("lions", "tigers", "bears");
Map<Integer, Set<String>> map = ohMy.collect(Collectors.groupingBy(String::length,Collectors.toSet()));System.out.println(map); // {5=[lions, bears], 6=[tigers]}

* groupingBy(Function f, Supplier s, Collector dc) -> It introduces a Supplier that can modify the type of map; for instance, a TreeMap can be returned in place of the default return type HashMap.

var ohMy = Stream.of("lions", "tigers", "bears");
TreeMap<Integer, Set<String>> map = ohMy.collect(Collectors.groupingBy(String::length,TreeMap::new,Collectors.toSet()));
System.out.println(map); // {5=[lions, bears], 6=[tigers]}

```
##### Partitioning 
* With partitioning, there are only two possible groups: true and false. Partitioning is like splitting a list into two parts.
```
* partitioningBy(Predicate p)

var ohMy = Stream.of("lions", "tigers", "bears");
Map<Boolean, List<String>> map = ohMy.collect(Collectors.partitioningBy(s -> s.length() <= 5));
System.out.println(map); // {false=[tigers], true=[lions, bears]}

* partitioningBy(Predicate p, Collector c)

var ohMy = Stream.of("lions", "tigers", "bears");
Map<Boolean, Set<String>> map = ohMy.collect(
Collectors.partitioningBy(s -> s.length() <= 7,Collectors.toSet()));  // instead of downstream collector we could also use any other collector like       
                                                                      // Collectors.counting()));, that will return output {false=0, true=3}
System.out.println(map); // {false=[], true=[lions, tigers, bears]}

```
* mapping - mapping allow to add additional collector to provide result

```
// bellow example first group by string length and then mapping function allow next level operation to find minimum value amongst grouped value

 Map<Integer, Optional<String>> map = ohMy.collect(
                Collectors.groupingBy(
                        String::length,
                        Collectors.mapping(
                                s -> s,
                                Collectors.minBy((a, b) -> a.charAt(0) - b.charAt(0)))));
        System.out.println(map); // {5=Optional[bears], 6=Optional[tigers]}
```
###### Teeing

* teeing is used to perform multiple operations on stream, bellow example joining string with "," as seperator as well " " as seperator. 
```
var list = List.of("x", "y", "z");
Separations result = list.stream()
.collect(Collectors.teeing(
Collectors.joining(" "),
Collectors.joining(","),
(s, c) -> new Separations(s, c)));
System.out.println(result);

```
###### Spliterator

* A Spliterator provides this level of control over processing. It starts with a Collection or a stream—that is your bag of food. You call trySplit() to take some food out of the bag. The rest of the food stays in the original Spliterator object.

| Method | Description |
|--------|-------------|
| `Spliterator<T> trySplit()` | Returns Spliterator containing ideally half of the data, which is removed from the current Spliterator. This method can be called multiple times and will eventually return null when data is no longer splittable. |
| `void forEachRemaining(Consumer<T> c)` | Processes remaining elements in Spliterator. |
| `boolean tryAdvance(Consumer<T> c)` | Processes a single element from Spliterator if any remain. Returns whether element was processed. |

```
var stream = List.of("bird-", "bunny-", "cat-", "dog-", "fish-", "lamb-","mouse-");
Spliterator<String> originalBagOfFood = stream.spliterator();
Spliterator<String> emmasBag = originalBagOfFood.trySplit();
emmasBag.forEachRemaining(System.out::print); // bird-bunny-cat-
Spliterator<String> jillsBag = originalBagOfFood.trySplit();
jillsBag.tryAdvance(System.out::print); // dog-
jillsBag.forEachRemaining(System.out::print); // fish-
originalBagOfFood.forEachRemaining(System.out::print); // lamb-mouse-
```


### Exception handling

```
// For bellow method which is throwing checked exception

private static List<String> create() throws IOException {
throw new IOException();
}

// bellow code will not comple as lambda does not support thorows declaration
Supplier<List<String>> s = TestExample::create;

// bellow is the way to handle checked exception

// handle checked exception inside a method
private static List<String> createSafe() {
try {
return ExceptionCaseStudy.create();
} catch (IOException e) {
throw new RuntimeException(e);
} }
// call safe method rather than directly calling method thorwing checked exception
Supplier<List<String>> s = TestExample::createSafe;            

```
