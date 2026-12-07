# Cracking the Java Coding Interview

## 1. What is Java?
<details>
  <summary>Short Answer</summary>

A programming language
</details>

<details>
  <summary>Lesser Short Answer</summary>

An object-oriented programming language with some lists of functional programming in it and actually more and more. Object-oriented programming means four things `abstraction`, `encapsulation`, `inheritance` and `polymorphism` that Java supports all that. One restriction though, it does not support multiple linear returns meaning that one class can only extend one other class. And I have a last one for you, Java is a statically typed language meaning that the type of any variable you create or receive is known ad compiled time even if you define the type with vowel the compiler will guess the type of this variable for you
</details>

## 2. What is the Object class in Java?
<details>
  <summary>Short Answer</summary>
  
The super class of every class you can create
</details>

<details>
  <summary>Less Short Answer</summary>

When you create a class you can explicitly extend another class with the `extends` keyword. You can even declare that you extend the object class, this is fine it's dumb because you don't need it but it's legal.
  
Remember a class can only extend one class in Java, multiple linear returns is not allowed. If you do not declare that your class extends anything, which is fine, then the compiler will make your class extend the object class for you so in the end every class in Java extends the Object class
</details>

## 3. Can you cite methods from the Object class?
<details>
  <summary>Short Answer</summary>

`toString()`, `equals()` and `hashCode()`
</details>

<details>
  <summary>Less Short Answer</summary>

There are more. `getClass()` gives you the class of the subject `wait()`, `notify()` and `notifyAll()` these are used in concrete programming and never call these methods unless you really know what you're doing here. `finalize()`, that one you should not override it anymore because it is deprecated and whatever you put in this method is most of the time buggy, most of the time, and the last one is `clone()` same stay away from this method so in a nutshell `toString()`, `equals()` and `hashCode()` these are the most used ones
</details>

## 4. What are the differences between String and array of chars (char[])?
<details>
  <summary>Short Answer</summary>

String is an object with many useful methods, An array only has methods from object and they are not very useful
</details>

<details>
  <summary>Less Short Answer</summary>

String of character is non-modifiable in Java, once you've created one you cannot modify it. The size of an array is fixed, once created you cannot add elements to it, but you can replace one element by another.

- String is a class with useful methods that chat[] has not
- String is non-modifiable

How can you compare string? Just use their `equals()` method, trying to compare an array with its `equals()` method doesn't do what you would expect. You need to use `equals()` from the arrays factory class(`Arrays.equals()`) and the same goes for the `toString()` method, you need to use `toString()` from the same arrays factory class(`Arrays.toString()`) to properly print an array.

One last word, you can create a string a prominent array of chars by calling `new String()` and passing this array as an argument

```java
char[] letters = {'h', 'e', 'l', 'l', 'o'};
String hello = new String(letters);
```

</details>

## 5. How do you sum the elements of an array?
<details>
  <summary>Answer</summary>

Two solutions are, a dumb one & old-fashioned that everyone knows, and a great one

- The first one iterate over the array, add the elements to the sum variable, don't forget to set it to zero at the start and you're done and the result is 10.
```java
int[] ints = {0, 1, 2, 3, 4};
int sum = 0;
for (int element: ints) {
    sum += element;
}
System.out.println("sum = " + sum); // sum = 10
``` 
- The second one, make your stream from your array and just call `sum()`, of course the result is the same and by the way you can also call `min()`, `max()` and `average()` on the stream. Yes this is the one I prefer, it's simpler cleaner and more readable
```java
int[] ints = {0, 1, 2, 3, 4};
int sum = Arrays.stream(ints).sum();
System.out.println("sum = " + sum); // sum = 10
double average = Arrays.stream(ints).average().orElseThrow();
System.out.println("average = " + average); // average = 2.0
``` 
</details>

## 6. What is the JVM?
<details>
  <summary>Short Answer</summary>

Java Virtual Machine
</details>

<details>
  <summary>Lesser Short Answer</summary>

The piece of software that can run your Java code. The JVM does many things for you besides running your application among many other things. It handles the memory of your application with an element called the `Garbage Collector` or `GC`. It optimizes the code that you're running with another element called the `Just In Time` compiler or `JIT` and it handles the security of your application making sure that no undesired code can sneak in and be executed on your behalf.

One last word, if someone talks to you about HotSpot that's the name of the open sourced jvm developed by defaults at the Open JDK.
</details>

## 7. How can you sort an array?
<details>
  <summary>Short Answer</summary>

There is a method for that called `Arrays.sort(tab)` that's all. Pass your retreat and that's it.
</details>

<details>
  <summary>Less Short Answer</summary>

When you need to sort something, forget about writing a sort algorithm yourself. What about the best sorting algorithm?, that's actually a tough question but you don't need to worry about that because a `Arrays.sort(...)` does the job for you. Now if you really want to shine during an interview, you can cite three algorithms, `QuickSort`, `HeapSort` and `TimSort`. The one used in a `Arrays.sort(...)` is called `Dual Pivot Quicksort`.

One last word, never cite `BubbleSort` unless you want to say that it's a terrible algorithm
</details>

## 8. What is the main characteristic of the String class?
<details>
  <summary>Short Answer</summary>

This class(String) is non-modifiable
</details>

<details>
  <summary>Less Short Answer</summary>

There is no way to modify an instance of the string class that one it has been created so if you call `"string".toUpperCase()`, it does not change a string, it creates a new strings that holds the results. If you really want a string of characters that you can modify then you can use a specific class called `StringBuilder`. It's not a string it actually wraps an array of chars or bytes you can modify the content of this array and you can create a string from it by calling `toString()` on it.

One last word, you use a plus(`+`) to concatenate strings, forget about using the old string builder pattern, it's useless well most of the time
</details>

## 9. What is the difference between equally call(==) and equals()?
<details>
  <summary>Short Answer</summary>

Equally called(==) compare the references and equals() calls a method
</details>

<details>
  <summary>Less Short Answer</summary>

If you compare strings with equal equal(==), you may get the answer false even if the strings have the same value. In a nutshell equal equal(==) is good to compare things that are not objects, int, long and alike.

You should never compare floats or double with equal equal(==) when you need to compare floats or double, what you should be doing is compute the absolute value of their differences and check if it is lesser than a very small value.

```java
float d1, d2;
if(Math.abs(d1 - d2) < 1e-7) {
    // d1 and d2 are equals
}
```

One last thing everything is a reference in Java so most of the time calling equal equal(==)  on object is wrong
</details>

## 10. What is the relationship between equals() and hashCode()
<details>
  <summary>Short Answer</summary>

Java specification says, if two objects are equals then they should have the same `hashCode()`
</details>

<details>
  <summary>Less Short Answer</summary>

It means that when you override `equals()` then you should always override `hashCode()` as well. The Java spec says two objects that are equals must have the same hash code but the contrary is not true, you can have two objects with the same hash code but that are different.

One last thing, always use your IDE to write these methods, first your IDE, do not forget to override both methods and second it will give you a better implementation than the one you will write well most of the time
</details>

## 11. How can you duplicate an array?
<details>
  <summary>Short Answer</summary>

You have two solutions `Arrays.copyOf()` and `System.arrayCopy()`
</details>

<details>
  <summary>Less Short Answer</summary>

You have a clone method on Arrays `array.clone()` internally, it returns an object that is cast to the right type so performance wise it's not ideal. Both `Arrays.copyOf()` and `System.arrayCopy()` need a destination array in which they copy your source array. `Arrays.copyOf()` of can truncate your source array if it's bigger than the destination array or compact it if it's smaller. `System.arrayCopy()` has a richer API. It can copy a portion of your source array in the destination array.

One last word, `Arrays.copyOf()` calls `System.arrayCopy()` internally, so you can use the one you prefer
</details>

## 12. How can you reverse a String?
<details>
  <summary>Short Answer</summary>

Wrap it in a `StringBuilder` and call `reverse()`
</details>

<details>
  <summary>Less Short Answer</summary>

The String.class is non-modifiable, so you cannot change what the string is. All you can do is create another string and that is the reverse of the first one, looping over the letters of your string to reverse it is actually what the reverse method from `StringBuilder` is doing so don't bother re-inventing the wheel, it's there for you to use it. StringBuilder is a modifiable class so the letters are reversed internally.
  
One last word, to get the reversed string, you just need to call `toString()` on your StringBuilder object
</details>

## 13. What is the functional interface?
<details>
  <summary>Short Answer</summary>

An interface with only one abstract method
</details>

<details>
  <summary>Less Short Answer</summary>

Functional interfaces can be implemented with `Lambda Expressions`. Java is a statically typed language so all your variables have a type and all these types are known at compile time. The type of a Lambda is always a functional interface, no exception. A functional interface can contain any number of default all static methods, it can have any method from the object class as abstract methods and only one abstract method that is the one that your Lambda has to implement.

One last word, you can add the `@FunctionalInterface` annotation on your interface, the compiler will then tell you if you got it right or not
</details>

## 14. What is the difference between overriding and overloading?
<details>
  <summary>Short Answer</summary>

`overriding` has to do with inheritance, `overloading` does not
</details>

<details>
  <summary>Less Short Answer</summary>

`Overloading` is the same method with different parameters, `overriding` is the redefinition of a method from a superclass in a subclass. When your code calls a method with different overloads, the compiler decides which method to call so overloading is result at compile time. This is called early binding. Overriding is not, the compiler cannot resolve the call, it is result at runtime this is called late binding.

One last word, you can prevent a method from being overridden by declaring it final with the `final` keyword, you cannot prevent the method from having different overloads
</details>

## 15. What is a Map?
<details>
  <summary>Short Answer</summary>

An object that maps keys to values
</details>

<details>
  <summary>Less Short Answer</summary>

Map is an interface from the `collections` framework, it's canonical implementation is a `HashMap`. You cannot have duplicates among the keys of a map and a given key can map a single value. There is no concept of multi-map in the `collections` framework where a key can be bound to several value, but you can map a key to a list of values. Only use non-modifiable objects for your keys, small strings, a few characters are enough or longs prefer them over integers even for small values.

One last word, the `HashMap` class supports null keys and null values but please don't do that, it will put you in trouble
</details>

## 16. What is an ArrayList?
<details>
  <summary>Short Answer</summary>

An implementation of the List interface backed by an array
</details>

<details>
  <summary>Less Short Answer</summary>

ArrayList is sometimes called the dynamic array because when the internal array of an ArrayList becomes full, it is transparently copied in a larger array. Be careful though because this array can only grow, it never shrinks so when all the ArrayList can become really fat in your application and eat up a lot of memory.

One last thing, ArrayList is your best choice for List implementation, forget about LinkedList. LinkedLists are good for Stacks, we'll talk more on that another time
</details>

## 17. What is Finally? & Explain Finally?
<details>
  <summary>Short Answer</summary>

`Finally` marks a block after a try block that is always executed when the try block exits
</details>

<details>
  <summary>Less Short Answer</summary>

Always means even if there is a return, a continue, a break or an exception that causes the try block to exit. The finally block is the key tool to properly clean up resources that are not `Auto Closable`, your best choice to open an auto closable resource is the try-with-resources statement because it takes care of the closing of this resource for you. Resources that are not Auto-Closable should be released in a finally block that's the case for `ReentrantLock` for instance or for `Semaphores`.

```java
class Scratch {
    public static void main(String[] args) {
        System.out.println("average = " + age());
    }
    private static int age() {
        try {
            return 1;
        } finally {
            return 2;
        }
    }
}
// average = 2
```

One last word, in case of a return in the try block the finally block is evaluated after the return
</details>

## 18. How to make a class Immutable?
<details>
  <summary>Short Answer</summary>

Use `records` if you can
</details>

<details>
  <summary>Less Short Answer</summary>

If you cannot use record, make all the fields of this class `final` and don't forget to make this class `final` also because if you don't someone could add some mutable state to this class using inner returns and pass it around using polymorphism. Do not forget to make defensive copies of the modifiable objects you get as arguments in your constructor like Lists, Maps and the alike and the same for your accessors make sure they do not leak references to your internal state that could be modifiable, use a defensive copy where you need it.

One last thing, String, Integer, Long and all the wrapper classes of the jdk are non-modifiable, you can check them to see how they work
</details>

## 19. What is the difference between String and StringBuffer and StringBuilder?
<details>
  <summary>Short Answer</summary>

`String` is non-modifiable, `StringBuilder` is modifiable and `StringBuffer` is thread safe
</details>

<details>
  <summary>Less Short Answer</summary>

`StringBuffer` is rarely used. `StringBuilder` is nice for certain string manipulations like reversing(`reverse()`) a string or inserting(`insert()`) a character. Should you use StringBuilder to concatenate strings? Most of the time no, if you're using Java 9 and later, string concatenation with plus(+) has been optimized. If you're using Java 8, then in many cases concatenation with plus is in fact compiled with `StringBuilder`

One last word, if you are joining string elements from a List or an Array consider using `String.join()` the `StringJoiner` class and the `Collectors.joining()` collector.
</details>

## 20. How to make a Singleton?
<details>
  <summary>Short Answer</summary>

One pattern, you use an `enum` with a single value
</details>

<details>
  <summary>Less Short Answer</summary>

The pattern that uses a class with a private constructor, a private static field and a factory method that tests if the private field is new or not is more complex either non-thread safe or buggy or both. Making it thread safe using a double check locking is also buggy, just look for this bug on your favorite search engine. Using an enum is super simple, thread safe, guaranteed bug free at the jvm level and recommended by the best experts.

One last word, this any based pattern is used in many places in the jdk, you can check the source code of the `Comparator.naturalOrder()` factory method for example
</details>

## 21. What is a static method?
<details>
  <summary>Short Answer</summary>

A method declared with the `static` keyword
</details>

<details>
  <summary>Less Short Answer</summary>

A method that you can invoke without creating any object. You can invoke a static method with a class name, you can even invoke a static method through a null object. A static method cannot call a `non-static` method from the same class. Static methods are useful to implement processors or computations, some classes only have static methods like Math, Arrays or Collections.

```java
class Scratch {
    public static void main(String[] args) {
        Scratch scratch = null;
        scratch.print();
    }
    private static void print() {
        System.out.println("print...");
    }
}
```

One last word, static methods are sometimes called Factory methods because they can be used to create objects in a certain way like `List.of()` that creates an empty list. Classes with only static methods are sometimes called Factory classes.
</details>

## 22. How can you find a character in a String?
<details>
  <summary>Short Answer</summary>

There is a method for that called `indexOf()`
</details>

<details>
  <summary>Less Short Answer</summary>

The `string.indexOf()` method has several overloads, one just take a character in the form of an int, another char and int because Java supports Unicode and some characters cannot be encoded on a single char, another one takes a string because `indexOf()` can also find small strings in bigger strings. Both can also take an index used to start the search from, indexOf returns the index or the first occurrence of the character or the string so if you want to find all the occurrences of a single letter you can loop in that way.

```java
public static void main(String[] args) {
    String s = "abcabcabd";
    int index = s.indexOf('b');
    System.out.println("index: " + index);
    while (index > 0) {
        index = s.indexOf('b', index + 1);
    }
    System.out.println("index: " + index);
}
```

One last word, is the character or the string is not found index of returns -1
</details>

## 23. What is a method reference?
<details>
  <summary>Short Answer</summary>

Another way of writing a Lambda expression
</details>
<details>
  <summary>Less Short Answer</summary>

There are four kinds of method references;
- `static method references`, this operator can be written in that way, and it also works with other types
```java
DoubleUnaryOperator op = d -> Math.sqrt(d);
DoubleUnaryOperator op = d -> Math::sqrt;
```
- `bound method references`, the classical `System.out::println` is a bound method reference
```java
Consumer<String> c = s -> System.out.println(s);
Consumer<String> c = System.out::println;
```
- `unbound method references`, are they may look like static calls like this one, but they are not so be careful
```java
ToIntFunction<String> f = s -> s.length();
ToIntFunction<String> f = String::length;
```
- `constructor method references` like this one
```java
Supplier<List<String>> sup = () -> new ArrayList<>();
Supplier<List<String>> sup = () -> ArrayList::new;
```

One last word, to translate a method reference to Lambda, you need to know its exact type. One very last word, method references are there to improve the readability of your code so if you feel your code is actually less readable with them don't use them
</details>

## 24. What is the default method?
<details>
  <summary>Short Answer</summary>

It's a regular method written in an interface

`Default method = Concrete methods in an interface`
</details>
<details>
  <summary>Less Short Answer</summary>

Default methods have been added to the language in Java 8.

`Java 7: no default methods`

Prior to that all the methods in an interface had to be `abstract` so the abstract keyword for abstract methods is not mandatory in interfaces, for regular concrete methods you need to add the default keyword thus their name default method. Apart from that default methods are just regular methods. A default method from an interface can be used by any object that implements that interface, and they can be overridden in any concrete class.

One last word, in Java 8 default methods can only be `public` starting with Java 9 they can also be `private`
</details>

## 25. What does JIT mean?
<details>
  <summary>Short Answer</summary>

JIT stands for `Just In Time Compiler`
</details>
<details>
  <summary>Less Short Answer</summary>

What you have in a class file is the byte code of your class, this bytecode is first interpreted by your Java Virtual Machine. Running your Java code in that way is super slow so a first JIT compiler called `C1` compiled it to machine language. The C1 compiler does a nice job but your compiled code can be optimized even further. That's the job of a second JIT compiler `C2`. C2 carefully analyzes the way your code is running and compiles it again to leverage some more optimization.

One last word, if at some point C2 sees that it can do better, it will de-optimize your code and optimize it again
</details>

## 26. What kind of method can you override?
<details>
  <summary>Short Answer</summary>

Instance methods
</details>
<details>
  <summary>Less Short Answer</summary>

`static` methods cannot be overridden because you call them using an explicit class name so even if a Class B extends a Class A and defines the same static method you can still call each of them. Instance method can be overridden as long as they are non-private, non-final and that their class can be extended. The obvious way to prevent a class from being extended is to make it `final`, but you can also declare it's NoArgConstructor private.

```java
class Scratch {
    public static void main(String[] args) {
        System.out.println("A: " + A.name());
        System.out.println("B: " + B.name());
        // A: A
        // B: B
    }
}
class A {
    public static String name() {
        return "A";
    }
}
class B extends A {
    public static String name() {
        return "B";
    }
}
```

- Safe way: copy the method declaration

One last word, the safest way to override a method, just to copy its declaration in your extending class with the written type, the parameters and the exceptions, but you can be more certain than that and that will be for another time
</details>

## 27. What is the signature of a method?
<details>
  <summary>Short Answer</summary>

Its name and its parameters
</details>
<details>
  <summary>Less Short Answer</summary>

Neither the return type of a method nor its declared exceptions are part of its signature because all the methods of a given class must have different signatures, you can have several methods with the same name as long as they have different parameters and these methods can have different written types, but it is not legal to have two methods with the same name, same parameters and just a different return type because they would have the same signature.

```java
class Scratch {
    public void print(String name) {
        System.out.println("print:" + name);
    }
    
    // Compiled Error: 'print(String)' is already defined in 'Scratch'
    public String print(String name) throws Exception {
        System.out.println("print:" + name);
        return name;
    }
}
```

One last word, this rule holds even if one of this method is abstract because it would force the implementation to break this rule

```java
abstract class AbstractScratch {
    public abstract void print(String name);

    // Compiled Error: 'print(String)' is already defined in 'AbstractScratch'
    public abstract String print(String name) throws Exception;
}

```
</details>

## 28. What is a marker interface?
<details>
  <summary>Short Answer</summary>

An interface with no method that is just here to Mark a class
</details>
<details>
  <summary>Less Short Answer</summary>

Being a marker interface is not really a language or an API notion, it's just a way of describing the nature of some interfaces. There are several examples in the JDK of such interfaces `serializable` of course that allows the instance of a class to be serialized and the `cloneable` that allows instances of a class to be cloned.

One last thing, because there is no method in these interfaces, you need to check if the object you have is an instance of this interface. It can be done with `instanceOf()` or directly at the class level with the method is assignable from defined on the class of Class (`Class.isAssignableFrom()`)
</details>

## 29. What is the difference between Collection and Set?
<details>
  <summary>Short Answer</summary>

There are no duplicate elements in the Set
</details>
<details>
  <summary>Less Short Answer</summary>

`Collection` and `Set` are interfaces from the collections framework. `Set` extends Collection all the instance method defined in the Set interface override method from collection and are re-defined to modify the semantic. They do not work in the same way. The set interface is implemented by `HashSet` which has another very interesting property, its implementation of the `contains()` method is super fast, much faster than the one from ArrayList.

One last word, if you need both the iterability property of ArrayList and the fast container implementation, you may take a look at the `LinkedHashSet` class which unfortunately is not a List.
</details>

## 30. How does finalize() work?
<details>
  <summary>Short Answer</summary>

It does not work
</details>
<details>
  <summary>Less Short Answer</summary>

`finalize()` has been deprecated in Java 9 and deprecated for removal in Java 18, so stop using it. `finalize()` is supposed to be a method called by some undefined elements when the garbage collector detects that an object is not reachable anymore.

Here are two of the major issues with finalizer; First, the thread running finalized is not specified those are that you can get race conditions in this method. Second, it may take a lot of time for this method to be called, the correctness of your code should never rely on the fact that finalize is called.

One last word, there is a replacement pattern called `The Cleaner Pattern`, you can check the cleaner class for more information
</details>

## 31. What are the main features of java 8?
<details>
  <summary>Short Answer</summary>

Lambda Expressions
</details>
<details>
  <summary>Less Short Answer</summary>

This version so Lambda expression added to the language but there are many other things that have been added to Java 8. The collections frameworks has been rewritten with many new features and methods. The stream API is a very clean implementation of `map`, `filter`, `reduce` that you can use in parallel. The completable future API is an asynchronous programming model added to the JDK and many many small things here and there to make your developer life better. 

One last word, Java 8 was released in March 2014 as of this recording that was 9 years ago if you're still working on this version, you should really consider moving to a more recent one
</details>

## 32. Do streams and collections have common methods?
<details>
  <summary>Short Answer</summary>

Yes and no, they do have one method that is called the same and take the same parameter
</details>
<details>
  <summary>Less Short Answer</summary>

This method is called `foreach()`, it takes a consumer and you have it on both the `stream` interface and the `iterable` interface that being said even if they are basically doing the same thing, these methods are not implemented in the same way. Most of the time you can call directly `collections.foreach(...)` instead of calling `collections.stream().foreach()` that makes you save the creation of the stream object if you don't use it why would you want to create it.

```java
List<String> letters = List.of("h", "e", "l", "l", "o");
letters.forEach(System.out::println);

letters.stream().forEach(System.out::println);
```

One last word, even if collections and streams are there to process data there are many differences between them but that's for another time
</details>

## 33. How can you tell that a string is an anagram of another string?
<details>
  <summary>Short Answer</summary>

The easy way, sort the letters of the strings and just compare them
</details>
<details>
  <summary>Less Short Answer</summary>

There is actually a much smarter way of doing that you can map each letter to prime number, for instance map A to 2, B to 3, C to 5 etc, then multiply all these numbers either two numbers you get are the same these strings are anagrams. It comes from the fact that the decomposition of an integer in a product of prime number is unique. The first method has a complexity of `n*log(n)` the second one is just `n` which is faster.

```
C -> 5
A -> 2
T -> 71
CAT -> 5*2*71 = 710
ACT- -> 2*5*71 = 710
```

One last word, be careful not to overflow when you're doing the multiplication, it can happen for long strings of characters
</details>

## 34. On what kind of source can you build a Stream?
<details>
  <summary>Short Answer</summary>

There is no short answer, there are many sources
</details>
<details>
  <summary>Less Short Answer</summary>

You can create streams on the following;

Collections of course this is the most common way but the jdk offers much more than that because you can also create a stream on the lines of a text file on the characters of a string of characters. On the elements of a string you split using a regular expression and several others plus. The stream API gives you what you need to connect the stream on your own source of data.

- Collections and array
- Lines of a text files
- Regular expressions
- You can build your own

One last word, be careful that the processing of a stream should not modify its source while it is consuming it. If you do that then the result you will get is unpredictable
</details>

## 35. What is the groupingBy()?
<details>
  <summary>Short Answer</summary>

A collector, you can use to build maps that are in fact histograms from the elements of a stream
</details>
<details>
  <summary>Less Short Answer</summary>

The pattern is `stream().collect(...)` and pass `Collectors.groupingBy(...)` and then you need to pass a function to this groupingBy(). This function maps each element of your stream to a key that is then added to your map. The corresponding element is itself added to a list bound to this key so if several elements of your streams are mapped to the same key you will find them together in this list.

```java
cities().stream().collect(Collectors.groupingBy(City::state))
// -> Map<State, List<City>>
```

One last word, you can post process this list with another collector, pass as a second argument to this groupingBy(), this other collector is called the Downstream Collector.
</details>

## 36. What is the difference between FIFO and LIFO?
<details>
  <summary>Short Answer</summary>

`FIFO` is a queue, `LIFO` is a stack
</details>
<details>
  <summary>Less Short Answer</summary>

`FIFO` stands for `F`irst `I`n `F`irst `O`ut and `LIFO` stands for `L`ast `I`n `F`irst `O`ut.

There are two interfaces in the jdk to model these, queue, that models the FIFO that is extended by `deque` and that's the second interface that models for LIFO. The preferred implementation for both of these interfaces is `ArrayDeque` but it's not thread safe. If you need a thread safe implementation you can use a `ConcurrentLinkedQueue` for queue or `ConcurrentLinkedDeque` for deque.

One last word, there is a Stack class in a jdk that is an extension of the Vector class. Both `Stack` and `Vector` have been deprecated a long time ago, so you should not use them anymore
</details>

## 37. What is the GOF?
<details>
  <summary>Short Answer</summary>

The nickname of the fundamental book on design patterns
</details>
<details>
  <summary>Less Short Answer</summary>

The full title of this book is `Design patterns; Elements Of Reusable Object-Oriented Software`. It was published in 1994. The four authors are `Erich Gamma`, `Richard Helm`, `Ralph Johnson` and `John Vlissides`. This book contains a 23 design patterns in three categories; 

- Creational: with the Builder, the Factory, the Singleton
- Structural; with the Adapter, the Decorator, the Proxy
- Behavioral; with the Iterator the Strategy, the Visitor.

One last word, this book is a must-read. The examples are written in C++ but it's easy enough to convert them to Java or to your favorite language
</details>

## 38. How can you create a Comparator?
<details>
  <summary>Short Answer</summary>

Just use the factory methods of the `Comparator` interface
</details>
<details>
  <summary>Less Short Answer</summary>

This interface has a bunch of factory methods to create comparators that compare objects using one of their fields, it also has default methods to modify the behavior of a given comparator. For instance, you can compare people using their last name and in case you have people with the same last name you can then compare them using their first name. In case you want to use this comparator to sort a list of people but need to sort them in the reverse order and then you can call reversed() on an existing comparator.

```java
var userComparator = Comparator
        .comparing(User::lastName)
        .thenComparing(User::firstName)
        .reversed();
```

One last thing, null values are always painful to handle when you want to sort a list. The comparator interface has also a `nullsFirst()` and `nullsLast()`.

```java
var userComparatorWithNullsFirst = Comparator.nullsFirst(userComparator);
var userComparatorWithNullsLast = Comparator.nullsLast(userComparator);
```
</details>

## 39. Can you cite functional interfaces that existed before Java 8?
<details>
  <summary>Short Answer</summary>

`Runnable`, `Comparator`, `Iterable`
</details>
<details>
  <summary>Less Short Answer</summary>

They are actually more, the definition of a functional interface is such that some existing interfacers became functional with Java 8. Because you can implement a functional interface with a Lambda, it means that if you have old interfaces in your application that qualify for functional interfaces and then you can use lambdas to implement them without having to recompile them. That's why the `@FunctionalInterface` annotation is not mandatory on the functional interface.

One last word, you want more sure `Executor` even `Comparable` is a functional interface though I'm not sure that you want to implement this one with another expression
</details>

## 40. How can you open a file for writing some text?
<details>
  <summary>Short Answer</summary>

There is a factory method for that in the `Files` class
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually two patterns; one from the old days of `java.io` and the less old one from `java.nio` and this is the one you should prefer. The exact pattern is the `Files.newBufferedWriter(...)` that takes a path as an argument, it has several overloads.

```java
var writer = Files.newBufferedWriter(
        path,
        StandardCharsets.ISO_8859_1,
        StandardOpenOption.CREATE,
        StandardOpenOption.APPEND
);
```

You can specify the Charsets used by your text file, the default value being utf-8 and you can specify some open options. Do you want to create the file if it does not exist and if it does do you want to erase its content or append to it?

One last word, what you get is still a buffered writer that you can still decorate if you need
</details>

## 41. What is the difference between a Sorted and an Ordered Collection?
<details>
  <summary>Short Answer</summary>

Sorted means that you can compare your elements, Ordered means that you can access them using an index
</details>
<details>
  <summary>Less Short Answer</summary>

It has to do with how you can iterate over the elements of your collection. The sorted collection gives you the smallest element first up to the largest one. If you add an element to a sorted collection, you may change the iteration order. An ordered collection on the other hand respects the order in which you add your elements so the first element is the first that has been added up to the last one.

One last word, ordered collections are modeled by the Lists in the collection framework, your favorite implementation is a `ArrayList` and sorted collections are modeled by NavigableSet implemented by `TreeSet`
</details>

## 42. How can you open a file for reading binary data?
<details>
  <summary>Short Answer</summary>

There is a factory method for that on the `Files` class
</details>
<details>
  <summary>Less Short Answer</summary>

The all patterns from Java 1.1 based on the decoration pattern are still there, but you should use the Files factory class to create your readers, writers, input stream and output stream.

```java
Files.newInputStream(path);
```

The implementations you will get are built on top of `java.nio` and they are going to give you better performances. You can still use The Decorator pattern if you need to build data input stream or data output streamed, gzip streams or streams that mixed text and data. 

One last word, using the patterns from the Files factory class also give you final control on the opening of files on the `CharSet` you can use to read your text files and they are built to use the path object instead of file objects which is better
</details>

## 43. How can you print an array on the console?
<details>
  <summary>Short Answer</summary>

Use the factory method from the `Arrays` class

```java
Arrays.toString(array);
```
</details>
<details>
  <summary>Less Short Answer</summary>

An Array is an object but with a default `toString()` method that you cannot override so printing it on the console directly gives you something that you do not want. You can call `Arrays.toString()` and pass your array it will print the content of your array on called toString() on each element of this array if it is an object. If you are not happy with the formatting you then need to iterate on the elements of this array or create a stream on it and create the strings of characters you need.

```java
var result = Arrays.stream(new String[]{"one", "two"})
        .map(Object::toString)
        .collect(Collectors.joining(",", "{", "}"));
System.out.println(result); // {one,two}
```

One last word, you can use arrays in the foreach pattern, this pattern works for any object that implements the `iterable` interface, now interval declares a foreach method, but you cannot call it on arrays
</details>

## 44. How does a SortedSet work?
<details>
  <summary>Short Answer</summary>

It is a Set that keeps its elements sorted
</details>
<details>
  <summary>Less Short Answer</summary>

First point, it's a Set so it does not have any duplicates if you add two elements that are equal then the second one will not be added. Second point the elements you add must be Comparable or if they are not you must provide a comparator when you create your SortedSet. If you provide a comparator, it will be used even if your elements are comparable and when you iterate over them they will be sorted in the increasing order. As of Java 6, you should favor `NavigableSet` instead of SortedSet that gives you more method than total Sets.

One last word, the default implementation is `TreeSet` which implements a Red Black Tree
</details>

## 45. What pattern has been used to create the Java I/O API?
<details>
  <summary>Short Answer</summary>

The Decorator Pattern
</details>
<details>
  <summary>Less Short Answer</summary>

The Decorator Pattern is a `Structural Pattern` from the `Gang of Four` (GoF) book. A decorator is in fact a wrapper on an object that extends the class of that object, it may add more methods or change the way the existing methods are working. Wrapping an existing object means that it's constructor takes an object of the superclass as a parameter so it is both `an extension` and `a composition` for instance `BufferedReader` extends Reader and adds readline() method, plus the reading works with a buffer.

One last word, you should use the `Files` factory class to build the base objects, you need to read and write content to files, but you can still decorate them to add features to the base objects you get
</details>

## 46. What are the different categories of design patterns?
<details>
  <summary>Short Answer</summary>

3 categories; `Creational`, `Structural`, `Behavioral`
</details>
<details>
  <summary>Less Short Answer</summary>

It refers to the `Gang of Four` (GoF) book a must-read for every developer. Some creational patterns; `Factory`, `Builder` and `Singleton`, some structural patterns; `Decorator`, `Facade`, `Proxy`, some behavioral patterns; `Iterator`, `Template Method` and a well-known `Visitor`. The GoF gives you C++ implementations, some of them are updated but the ideas are still excellent.

One last word, there are many patterns that are so widely used that you use them even if you don't know them. That's the case for the Iterator Pattern or the Factory Pattern
</details>

## 47. How can you count how many times a letter appears in a String?
<details>
  <summary>Short Answer</summary>

You need to iterate over the string in one way or another
</details>
<details>
  <summary>Less Short Answer</summary>

Two ways; first, you can look for your letter in a string with `indexOf()` until you don't find it anymore. `indexOf()` may take an index where it will start its search that's a quick and efficient pattern. Second pattern, you can stream on the letters of the stream removing the letters that do not match and count the result, efficient, more functional, more readable, this is the one I prefer.

```java
public void countLoop(String sentence, int letter) {
  int count = 0;
  int index = sentence.indexOf(letter);
  while (index >= 0) {
      count++;
      index = sentence.indexOf(letter, index + 1);
  }
  System.out.println(count);
}
public void countStream(String sentence, int letter) {
  long count = sentence.chars()
          .filter(c -> c == letter)
          .count();
  System.out.println(count);
}
```

One last word, the `count()` method return the long that you can safely cast to an end. A string of character is backed by an Array so there is no way you can have more than `Integer.MAX_VALUE` letters
</details>

## 48. What is a bucket in a Map?
<details>
  <summary>Short Answer</summary>

A cell in an array
</details>
<details>
  <summary>Less Short Answer</summary>

The HashMap class from the collections framework is backed by an `Array`, when you add a key to a HashMap a special hash code is evaluated for that key to choose which cell of the array will receive the key value pair. If there is already a different key value pair in this cell, this is called the `collision` and then a `LinkedList` is created to add this second pair and if there are too many, this LinkedList is actually replaced by your `Red Black Tree` to minimize collisions when the amount of key value pairs reaches `75%` of the size of the array then it is copied in a new larger array.

One last word, this copying incurs the re-hashing of all the keys present in a map which may be costly so be careful about that and try to create maps with the right size
</details>

## 49. What does Synchronized mean?
<details>
  <summary>Short Answer</summary>

It is a keyword that prevents more than one thread to execute a given block of code at the same time
</details>
<details>
  <summary>Less Short Answer</summary>

Synchronization has to do with concurrent programming, this block of code can be a delimited block inside the method or it can be the wall method static or not. All synchronized blocks need an object that they use as a key, you can use the same key for more than one synchronized block. In the case of a synchronized method then the key is the object itself or the class if the method is static. There are limitations with synchronized block that you don't have with `ReentrantLock` so we can use these objects instead.

One last word, never expose your key or your locks. It will help you prevent `Deadlocks` a situation that you absolutely want to avoid
</details>

## 50. What is the difference between a Collection and a Stream?
<details>
  <summary>Short Answer</summary>

A collection contains an object, a stream is empty
</details>
<details>
  <summary>Less Short Answer</summary>

A collection is meant to carry objects around with methods to handle them, most of the time your stream is an empty object that you can connect to a source of objects to process them. This source can be a collection, an array and many other things. You can even connect a stream to your own source of data if you need it. It will then process your elements one by one lazily. Some methods like `findAny()` or `allMatch()` can interrupt the processing of these objects.

One last word, there are actually two methods that need to remember the processed object; `distinct()` and `sorted()` so if you're using them then your stream will not be empty anymore
</details>

## 51. What is the difference between a File and a Path?
<details>
  <summary>Short Answer</summary>

A File is a class and the Path is an interface
</details>
<details>
  <summary>Less Short Answer</summary>

The File class is from Java 1.0 but is from `java.nio` released with Java 7. An instance of file is the same no matter what file system you're using because Path is an interface, the instance you build depends on the file system. You can get attributes that are specific to these file systems like security attributes. As of now, you should favor the use of path objects over file objects.

One last word, creating an instance of file all path does not create the corresponding file or directory on your disk, you need to call `createNewFile()` on the File class or the `Files.createFile()` Factory method that takes a path as an argument to do that
</details>

## 52. What is the difference between a Checked and an Unchecked Exception?
<details>
  <summary>Short Answer</summary>

You need to write special code to handle the checked exception, not for unchecked exceptions
</details>
<details>
  <summary>Less Short Answer</summary>

All your exceptions extend the `Exception.class` if an exception actually extends `Runtime` exception then it is an unchecked exception if it does not then it is checked exceptions. You need to handle your checked exceptions either by catching them or by declaring them in the `throws` clause of your methods and constructors. You do not need to do that for unchecked exceptions.

One last word, all these classes extend themselves the `Throwable.class` also extended by the `Error.class`. Errors are also unchecked exceptions but reserved for serious problems like Out Of Memory `OOM` error or Stack Overflow error
</details>

## 53. What is a Stream?
<details>
  <summary>Short Answer</summary>

An object that implements the `map`, `filter`, `reduce` pattern
</details>
<details>
  <summary>Less Short Answer</summary>

The stream consumes elements from a source and can do several operations, these operations are organized in a pipeline where each element is passed from one step of the pipeline to the next one. Mapping an element consists in transforming it, filtering consists in deciding if this element should be transmitted or not based on a predicate and reducing may consist in many things; summing the elements, extracting a min or a max or adding them to a list or a map.

One last word, the stream API allows you to conduct these computations in parallel, still you need to be careful with that as always when it comes to optimizations measure, don't guess
</details>

## 54. What is the hash code of an object?
<details>
  <summary>Short Answer</summary>

A mapping of an object to an integer
</details>
<details>
  <summary>Less Short Answer</summary>

The idea behind the hash code is to represent any object within it so that you can quickly tell if two objects are different by just comparing their hash code. Indeed, the specification says that two objects that are equal must have the same hash code but it turns out that two different objects may also have the same hash code so if two objects have different hash code then they cannot be equal but if they have the same hash code then you need to compare them to see if they are equal.

One last word, there are many ways of computing hash codes some are better than others, if you're not sure on what you need relying on your IDE to generate the hash code method is probably your safest choice.
</details>

## 55. What is an ExecutorService?
<details>
  <summary>Short Answer</summary>

An object to which you can submit tasks to be executed in another thread
</details>
<details>
  <summary>Less Short Answer</summary>

ExecutorService is an interface part of the `java.util.concurrent` API added to the `JDK 5` in 2004. It's the preferred way to run tasks in another thread. In fact, you shouldn't be creating threads by calling `new Thread()` anymore. A task can be either a `Runnable` or `Callable` that you can implement with a lambda expression, submitting a task gives you a Future object that you can use to get a result and exception if something goes wrong. All that you can use to interrupt the running of this task.

One last word, an ExecutorService is sometimes called the `Pool of Threads` and most of the time it is but it can also create threads on demand which is what it is doing for Virtual Threads for instance.
</details>

## 56. What is an Iterator?
<details>
  <summary>Short Answer</summary>

An object used to iterate over the elements of a Collection
</details>
<details>
  <summary>Less Short Answer</summary>

Iterator is an interface with three method; `hasNext()` that tells you if there are more objects to iterate over we should call this method first then if it returns true, you can call `next()` to get the next object and move the iterator one step. It also has a `remove()` method that can throw an `UnsupportedOperationException` you need that if your collection is immutable. Most of the time you use iterators for collections but iterators can actually be created without them. For instance, you can create a `RangeIterator` that can iterate over a range of integers.

```java
import java.util.Iterator;

public class RangeIterator implements Iterator<Integer> {
    private int index = 0;
    
    public boolean hasNext() {
        return index < end;
    }
    public Integer next() {
        return index++;
    }
}
```

One last word, the iterator pattern is actually a pattern from the `Gang of Four` (GoF) book. Did I already mention that this book is a must-read?
</details>

## 57. What are the 4 Java I/O based classes?
<details>
  <summary>Short Answer</summary>

`Reader`, `Writer`, `InputStream` and `OutputStream`
</details>
<details>
  <summary>Less Short Answer</summary>

These are the 4 abstract classes that define the basic operations for reading and writing characters and binary data. They have been designed in the mid 90s and you should not use them directly anymore. The preferred patterns that you should use are the factory methods from the `Files.class`, these are a `new BufferedReader()` and `new BufferedWriter()` for the reading and writing of characters and `new InputStream()` and `new OutputStream()` for the reading and writing of binary data. These factory methods give you instances built on top of `java.nio`

One last word, you can still decorate the instances you get following the general pattern of the `java.io` API
</details>

## 58. How many objects can you put in a collection?
<details>
  <summary>Short Answer</summary>

It depends on the implementation you have
</details>
<details>
  <summary>Less Short Answer</summary>

`Arraylist` is backed by an Array so the limit would be `Integer.MAX_VALUE`, you may be thinking that LinkedList would allow you to store more objects but in fact many things will fail for a LinkedList with more objects than `Integer.MAX_VALUE`. LinkedList counts its element with a field called `size` that is an int and bad things will happen if size reaches `Integer.MAX_VALUE`. The `toArray()` method from LinkedList will not work super well neither since Arrays are also indexed by int.

One last word, the same limit also exists from `Maps` but don't worry there is little chance that you can reach that limit without reaching other limitations in your application.
</details>

## 59. What is the maximum length of a String in Java?
<details>
  <summary>Short Answer</summary>

It cannot be longer than `Integer.MAX_VALUE` because it is backed by an Array
</details>
<details>
  <summary>Less Short Answer</summary>

First, that would be a very long string indeed and second the number of characters in a string may be different than the length of this array. The reason being there are many characters that are actually encoded on more than one byte.

One last word, the `String.class` changed in 2017 with Java9. The internal array used to be an array of chars 16 bits, it is now an array of bytes 8 bits. This optimization is called `Compact Strings` and can tremendously reduce the memory footprint of your application. One more reason to upgrade to the latest versions of the JDK.
</details>

## 60. How does a Set know that it already contains an element?
<details>
  <summary>Short Answer</summary>

It uses the `hashCode()` of the object, if it finds something then it calls the `equals()` method
</details>
<details>
  <summary>Less Short Answer</summary>

A HashSet stalls its objects in the cells of an Array. The index of the cell for a given object is computed from the `hashCode()` of this object. This process is very fast because it does not depend on the amount of elements you have in your Set. Of course there is a mechanism to handle collisions that is if two different objects happen to have the same hash code.

One last word, because of that HashSet will not work if you override `equals()` for your object without overriding `hashCode()` and one very last word, do not mutate an object once it has been added to a set because you will not be able to find it again

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        this.age = age;
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        Person person = (Person) obj;
        return age == person.age && Objects.equals(name, person.name);
    }

    @Override
    public String toString() {
        return name + " (" + age + ")";
    }
}
class Scratch {
    public static void main(String[] args) {
        Set<Person> set = new HashSet<>();

        Person person = new Person("John", 30);
        set.add(person);

        System.out.println("Set contains: " + set.contains(person)); // true

        // Mutate the object after adding it to the Set
        person.setName("Jane");
        person.setAge(25);

        // Try to find the object in the Set again
        System.out.println("Set contains: " + set.contains(person)); // false

        // The object is still in the Set, but we can't find it because its hash code has changed
        System.out.println("Set elements: " + set);
    }
}
/*
Set contains: true
Set contains: false
Set elements: [Jane (25)]
 */
```
</details>

## 60a. Ad Episode
<details>
  <summary>Answer</summary>

Question number wait I actually did 60 questions that's one hour and one hour is probably longer than most Java coding interviews at least for the technical parts so that's great. Don't worry, there are so many possible questions to be asked that yes there is still plenty of content to cover.

I just would like to take a small break to let you know that I absolutely value your feedback and read all the comments you make so please keep them coming questions, suggestions, anything. Some questions in the comments actually became episodes so that's great thank you for that.

One last word, I created a playlist with all the episodes you can find a link in the descriptions and one very last word, next question 61 will be a real question so stay tuned for more
</details>

## 61. How is `Arrays.asList()` working?
<details>
  <summary>Short Answer</summary>

`Arrays.asList()` wraps an array and exposes it as a List

- It does not copy it
</details>
<details>
  <summary>Less Short Answer</summary>

First, you can call `Arrays.asList()` with a vararg but you can also pass an Array. Avoid passing an array of primitive types because what you will get is a list with a single element being the array itself. If you modify the array you pass then it will modify the list itself because as I said there is no defensive copy of this array. You can modify the elements of this list but you cannot `add` or `remove` elements from it because you know it's actually an Array.

One last word, so what you get with the `Arrays.asList()` is not an Unmodifiable List because you can still change its elements, if what you need is an Unmodifiable List you may consider using `List.of()`
</details>

## 62. Can you cite some methods from the Stream API?
<details>
  <summary>Short Answer</summary>

The 3 basic methods are `map()`, `filter()` and `reduce()`
</details>
<details>
  <summary>Less Short Answer</summary>

Those are that you will not use reduce match because you have many specialized method to reduce the elements of your stream like `toList()`, `forEach()`, `findFirst()` or `findAny()`. Other intermediate methods you can cite `flatMap()` of course `distinct()`, `sorted()` . 2 things you absolutely need to avoid. Avoid using `pick()` unless you need to debug your stream. `pick()` is useless in production, second don't do any side effect in any method of the stream API. It will put you in trouble.

One last word, you can also reduce your stream with the collector API, there are a bunch of available characters in the `Collectors` factory class and you can even create your own.
</details>

## 63. What is the `var` keyword in Java?
<details>
  <summary>Short Answer</summary>

A keyword you can use in methods to avoid having to specify the type of a local variable
</details>
<details>
  <summary>Less Short Answer</summary>

`var` is for local variables only, you cannot use it for fields for instance. You may use it for `Anonymous Classes` and in that case you will have access to the method you add in your Anonymous class that are not defined in the original type. The type of an Anonymous class is called the Non-Denotable type, you can add fields and method to it and access them if you declare your variable with the `var` keyword.

```java
var v = new Object() {
  private int i = 0;
  public int index() {
      return i;
  }
};
println("i = " + v.index());
```

One last word, you can use your IDE to see the type in further by the compiler and sometimes the result is unexpected
</details>

## 64. How can you create an Unmodifiable List?
<details>
  <summary>Short Answer</summary>

With the factory method `List.of()`
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually several ways to do that but `List.of()` is the preferred one, be careful with the behavior of `Collections.unmodifiableList()` what it gives you is an unmodifiable view of a list but the list you give as an argument is not defensive copied so if you modify it then this modification will be seen through the view, on the other hand you can pass an array to `List.of()` that will be copied so no funny behavior there.

One last word, be careful because `List.of()` does not accept null values. Why would you put null values in a list? You will get an exception at runtime if you pass an array with a null value in it
</details>

## 65. How can you start a thread?
<details>
  <summary>Short Answer</summary>

There is a `start()` method on a `Thread.class`

`Call start(), not run()`
</details>
<details>
  <summary>Less Short Answer</summary>

Two things a thread is either built on a Runnable or is a Runnable itself, in both cases a common mistake is to call the run method instead of start. `run()` will execute your Runnable but in the current thread not in a new thread. Second, calling `start()` is okay for testing, learning and exploring how threads are working. In a production environment, you should not launch your threads by hand. You should use instead the `ExecutorService` Pattern.

One last word, JDK 21 adds new factory methods on the Thread class to create both `Platform` threads and `Virtual` threads, but that would be for another time
</details>

## 66. How can you create a file on the disk with Java I/O?
<details>
  <summary>Short Answer</summary>

Use the `createFile()` factory method from the `Files.class`

```java
Files.createFile(...)
```
</details>
<details>
  <summary>Less Short Answer</summary>

There is also a `createNewFile()` on the File class that is the legacy way of creating files. Creating a writer on output stream on a File can also create this file for you, once again the preferred pattern are in the Files factory class, you can check the `new BufferWriter()` or `new OutputStream()` factory methods they both take an open option arguments standard open options include read(), write(), append(), create() or createNew() among others.

One last word, depending on your file system, you can also pass 5 attributes to a file creation to handle security for instance
</details>

## 67. What is the class named Class?
<details>
  <summary>Short Answer</summary>

The class that models classes
</details>
<details>
  <summary>Less Short Answer</summary>

The JVM creates an instance of this class for each class it loads. The simplest ways to get a reference on the class objects is to call `getClass()` on any object but you can also use the class itself directly like `String.class` or call the `Class.forName("...")` method passing the name of the class as a string. In any case you always get the same reference to a given class there is only one instance of the Class.class that models the String class for instance.

```java
var c1 = "hello".getClass();
var c2 = String.class;
var c3 = Class.forName("java.lang.String");
```

One last word, the Class class is the entry point of the reflection API which gives you a way to manipulate objects reflectively, a technique that is used by many frameworks
</details>

## 68. How can you find duplicates in a List?
<details>
  <summary>Short Answer</summary>

It really depends on what you need
</details>
<details>
  <summary>Less Short Answer</summary>

You can check if your list has duplicates by putting this List in a Set and comparing the size of the set with the size of the list. You could also use a stream calling `distinct()` and count()` method on it which also builds the Set internally. If you need to find the duplicate elements themselves then you need to build an histogram of these elements, create a stream on the list and group the elements by themselves counting them with the counting character.

```java
List<T> list = ...;

Map<T, Long> histo = list.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
```

One last word, these techniques are all using Maps, a Set is in fact a map. With maps you can solve this problem in one pass over your data but you consume more memory. As usual there is a trade-off between computing time and memory conception.
</details>

## 69. What is a Sealed type?
<details>
  <summary>Short Answer</summary>

A type that knows all of its extensions
</details>
<details>
  <summary>Less Short Answer</summary>

It can be any type interface, class or abstract class. You need to declare it with the `sealed` keyword and then declare the permitted types with the `permits` closer. Now there are constraints on these permitted types; first, they need to be declared in the same package or in the same module. Second they need to be either `final`, `sealed` or declared `non-sealed enum and records are actually final types so you cannot create an open hierarchy by accident, the non-sealed declaration is there for that.

```java
sealed interface Shape permits Circle, Square, RandomShape {}
final class Circle implements Shape {}
record Square implements Shape {}
non-sealed class RandomShape implements Shape {}
```

One last word, seal types are enforced both at `compile time` and at `runtime`
</details>

## 70. How is `List.of()` working?
<details>
  <summary>Short Answer</summary>

It takes an Array or a vararg and makes a defensive copy to create an Unmodifiable List.
</details>
<details>
  <summary>Less Short Answer</summary>

You can use it with a vararg to create a pre-filled list but you can also pass an array, in that case remember that if it is an array of primitive types what you get is a list with one element which is your array probably not what you want. This List implementation does not accept null values, sometimes your IDE can warn you about that but in certain cases it cannot and you will get an exception at runtime.

```java
public static void main(String[] args) {
    int[] intArray = {1, 2, 3};
    List<int[]> intsList = List.of(intArray);
    System.out.println(intsList.size()); // > 1
}
// or
public static void main(String[] args) {
    Integer[] intArray = {1, 2, 3};
    List<Integer> intsList = List.of(intArray);
    System.out.println(intsList.size()); // > 3
}
```

One last word, you can also create sets with `Set.of()` that works in the same way as `List.of()` and modifiable defensive copy and null values not allowed.
</details>

## 71. What is the difference between Runnable and Thread?
<details>
  <summary>Short Answer</summary>

`Runnable` is an interface and `Thread` is a class
</details>
<details>
  <summary>Less Short Answer</summary>

The Runnable is a model for a task you can implement it with Lambda that does not take anything and returns nothing. You can execute this lambda by calling its `run()` method. You can then create a thread object passing your runnable as an argument and then execute this runnable in this thread by calling the `start()` method of that thread object. Be careful not to use the `thread.run()` method, it will execute your runnable but in the current thread.

```java
Runnable task = () -> System.out.println(Thread.currentThread().getName());

// or
Thread t = new Thread(task);
t.start();
t.run() // NO !!

// or
ExecutorService service = ...;
service.submit(task);
```

One last word, this pattern is okay for playing with threads and understanding how they work. In a real application, you should use the `ExecutorService` pattern instead of this one
</details>

## 72. What is the difference between `map()` and `flatMap()`?
<details>
  <summary>Short Answer</summary>

These are 2 methods from the stream API to map objects of a given type to objects of another type
</details>
<details>
  <summary>Less Short Answer</summary>

`map()` is super simple, it takes a function like `String::length` that maps strings of characters to their name.

```java
var lengthOfStrings = Stream.of("one", "two", "three")
        .map(String::length)
        .toList();
```
`flatMap()` works differently, it maps one-to-many relationships. The mapping function should itself return a stream of something and these streams are flattened by the flatMap() method, for instance given a stream of countries you can flatmap this stream to a stream of cities.

```java
record Country(List<City> cities) { }

List<Country> countries = ...;
List<City> cities = countries.stream()
        .flatMap(country -> country.cities().stream())
        .toList();
```
One last word, a mapping does not change the number of objects your stream processors, where a flatmap does. It can even produce zero elements
</details>

## 73. How is synchronization working?
<details>
  <summary>Short Answer</summary>

It works with the key held by the object you synchronize your block of code with
</details>
<details>
  <summary>Less Short Answer</summary>

This key is called the `monitor`, when a thread reaches a synchronized block or a method, it asks this object for its key. If the key is available, it takes it and run the code, if not it will have to wait until the key comes back. You absolutely want to avoid situations where the key never comes back usually because of `Deadlocks` but not only. In the case of an instance method, the object that holds the key is simply `this` and in the case of a static method, the object is the `class`.

One last word, try avoid synchronizing on objects that are public. That's a good rule to prevent Deadlocks, a situation you absolutely want to avoid
</details>

## 74. What is a generic type?
<details>
  <summary>Short Answer</summary>

A type that is parameterized over times
</details>
<details>
  <summary>Less Short Answer</summary>

Once defined along with the class, you can use this parameter in the class itself to define instance fields or instance methods. A single type can be parameterized over several types. Generics are massively used in athe JDK, all the collection framework, the stream API are using generics so you can check these classes to see how you can use them and how they were created.

```java
class Box<T> {
    void process() {
        Class c = T.class;  // NO !!
        T t = new T();      // NO !!
        T[] ts = new T[10]; // NO !!
    }
}
```

One last word, the type `T` is actually erased, it is replaced by object at runtime so there is a number of things you cannot do in your code. You cannot try to get the class of T because it will just return object, you cannot call `new T()` or `new Array<T>` neither
</details>

## 75. How can you stop a thread?
<details>
  <summary>Short Answer</summary>

You can't and you should not
</details>
<details>
  <summary>Less Short Answer</summary>

There are two methods on the thread class; `stop()` and `suspend()` that have been deprecated in Java 2 1998 that is more than 25 years ago. Now throw an `UnsupportedOperationException` so don't even think about using them. Why? the answer is actually not that simple. In short, they have been deprecated mainly for security reasons. Being able to stop a thread could put your application in an unpredictable state something you absolutely want to avoid.

One last word, you are not supposed to start no stop your threads by end anyway. The pattern you should be using is the `ExecutorService` pattern that takes care of your thread life cycle for you
</details>

## 76. How can you remove elements from a Stream?
<details>
  <summary>Short Answer</summary>

Use the `filter()` method
</details>
<details>
  <summary>Less Short Answer</summary>

Be careful though because the stream does not contain any object, it consumes objects from a source so saying removing objects from a stream is actually not correct what you're really doing is telling your stream do not process certain elements. Filtering uses a predicate that tests certain properties of the object and decide if it should be further processed or not. On this example, you only want to process the non-empty strings.

```java
Predicate<String> isEmpty = String::isEmpty;
Predicate<String> isNonEmpty = isEmpty.negate();
List<String> strings = ...;
List<String> nonEmptyStrings = strings.stream()
        .filter(isNonEmpty)
        .toList();
```

One last word, there are actually 2 other patterns that you can use to do that. `flatMap()` and `mapMulti()`. They are not really meant for that but in certain cases they can work better than filter
</details>

## 77. How is `Set.of()` working?
<details>
  <summary>Short Answer</summary>

It builds a set of its arguments if there are no duplicates among them
</details>
<details>
  <summary>Less Short Answer</summary>

The arguments are added one by one to an array of the right size using the `hashCode()` to detect any duplicates, if a duplicate is detected an `IllegalArgumentException` is immediately thrown. This method only requires one pass over your data because duplicates are not allowed in your arguments, it can create an array of the right size upfront making the memory conception minimal so all this is pretty optimal.

```java
public static void main(String[] args) {
    int[] ints = {1, 2, 3};
    Set<int[]> set = Set.of(ints);
    System.out.println(set.size()); // > 1
}
// or
public static void main(String[] args) {
    Integer[] ints = {1, 2, 3};
    Set<Integer> set = Set.of(ints);
    System.out.println(set.size()); // > 3
}
```

One last word, as usual be careful if you pass an array of primitive types because you will get a Set with a single element to your array which is usually not what you want.
</details>

## 78. How can you join Strings with a separator?
<details>
  <summary>Short Answer</summary>

You have a `join()` a factory method for that on the String class directly.

```java
List<String> strings = List.of();
var stringWithSeperator = String.join(",", strings);
```
</details>
<details>
  <summary>Less Short Answer</summary>

There are 2 overloads of this method, they both take a `delimiter` as a first argument and then you can pass a varargs or an array that's the first overloader or an iterable typically a collection and that's the second overload. If you need to add a prefix or a postfix to your string of character and then you can check the `StringJoiner.class` you can also reuse this StringJoiner if you have many strings to process.

```java

List<String> strings = List.of();
var joiner = new StringJoiner(",", "{", "}");
strings.forEach(joiner::add);
var stringWithSepPrefxSuffx = joiner.toString();
```

One last word, you can also check the collect `Collectors.joining()` pattern which does the same for the stream API. That's useful if you need to create this stream lazily without you having to buffer everything in a collection

```java
List<String> strings = List.of();
var stringWithSepPrefxSuffx = strings.stream()
        .collect(Collectors.joining(",", "{", "}"));
```
</details>

## 79. How can you modify your field using the Reflection API?
<details>
  <summary>Short Answer</summary>

You can use the `set()` method of the field class to do that

`Field.set(obj, value)`
</details>
<details>
  <summary>Less Short Answer</summary>

This method takes the instance you want to operate on and the value you want to fix, if you do not have access to this field because it is private for instance, you can still change it by calling its `Field.setAccessible(true)` passing true as an argument. It does not make the field public but suppresses the access controls made by the language.

One last word, you can actually mutate final fields in regular classes which this pattern which is really annoying but records are `protected` against that you cannot mutate them, one more reason to use records wherever you can
</details>

## 80. How can you declare a generic type on a Static Method?
<details>
  <summary>Short Answer</summary>

You need to define the type parameter along with the method declaration
</details>
<details>
  <summary>Less Short Answer</summary>

The type parameters you define on a class are only seen by the instance, fields and methods not by the static members. Suppose you have a Box<T> class and you want to define the static method copy(). To define the type parameter for this method you need to add it after the static keyword not also that if you have several static methods, each one needs to declare its own type parameter.

```java
class Box<T> {
    private T t;
    Box(T t) {
        this.t = t;
    }
    static <T> Box<T> copy(Box<T> box) {
        return new Box<>(box.t);
    }
}
```

One last word, you have many examples of that in the jdk, in the collections class for instance. They also use this word syntax question marks Super T `? super T` and question marks extensity `? extends` but that will be for another time
</details>

## 81. What does passing by value mean?
<details>
  <summary>Short Answer</summary>

It means that what you pass to a method is the value not a reference to this value
</details>
<details>
  <summary>Less Short Answer</summary>

The consequence is that if your method modify the argument it gets, the calling code does not see this modification, if what you pass is a primitive type changing it in your method does not change the value in a calling code. If what you pass is a reference changing the reference itself does not change it in a calling coder but if you change the content of the object reference then this change is seen in a calling code.

```java
class Scratch {
    public static void main(String[] arg) {
        Dog aDog = new Dog("Max");
        Dog oldDog = aDog;

        // we pass the object to foo
        foo(aDog);

        // aDog variable is still pointing to the "Max" dog when foo(...) returns
        System.out.println("3" + aDog.getName().equals("Max"));// true
        System.out.println("4" + aDog.getName().equals("Fifi"));// false
        System.out.println("5" + (aDog == oldDog)); // true
    }
    public static void foo(Dog d) {
        System.out.println("1" + d.getName().equals("Max")); // true
        // change d inside of foo() to point to a new Dog instance construct red with name member variable set to "Fifi"
        d = new Dog("Fifi");
        System.out.println("2" + d.getName().equals("Fifi")); // true
    }
}
class Dog {
    private String name;

    public Dog(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
/*
1true
2true
3true
4false
5true
*/
```

One last word, Java passes by value always no exception
</details>

## 82. What is the difference between an intermediate and a terminal operation?
<details>
  <summary>Short Answer</summary>

An intermediate operation returns a stream, the terminal operation returns something else including void
</details>
<details>
  <summary>Less Short Answer</summary>

The stream processes the data from the source only when it executes its terminal operation. If you do not call the terminal operation no data is processed, you can only call one intermediate or terminal operation on a given stream object. It makes the storing of a stream in a local variable useless.

One last word, some terminal operations do not need to call the intermediate operations of your stream. The reason why you should not do any side effect in an intermediate operations, there are situations where they will not be executed
</details>

## 83. What list can you pass to a method that takes a List of Number `List<Number>`?
<details>
  <summary>Short Answer</summary>

List<Number> is certainly not List<Integer> even though Integer extends Number
</details>
<details>
  <summary>Less Short Answer</summary>

Even if a Type U extends a type T, a `List<U>` does not extend the List<T>. The reason is that within the method that takes a list of numbers, you could add a float to that list but then if you pass a list of integers at runtime, you actually end up trying adding a float to a list of integers that would cause an exception.
```java
void process(List<Number> list) {
    list.add(3.14f); // Legal
}
List<Integer> ints = ...;
process(ints); // COMPILE ERROR
```
One last word, you could change your method and declare that it takes a list of question marks extends number(`List<? extends Number>`) and in that case you will be able to pass the list of Integer, Double and alike
```java
void process(List<? extends Number> list) {
  ...
}
List<Integer> ints = ...;
process(ints); // ok
```
</details>

## 84. What is a DeadLock?
<details>
  <summary>Short Answer</summary>

A situation where a first thread holds the lock and needs the second one to carry on its task and the second thread is holding that second lock and is waiting for the first one to carry on with its task
</details>
<details>
  <summary>Less Short Answer</summary>

This situation is really very bad, most of the time your solution would be to reboot your application, so you absolutely want to avoid it. It can also occur with the second lock that is outside of your application like in your database for instance.

One last word, one word of sound to avoid that never expose your locks as a public elements. Always use private fields to store your locks, it will help you most of the time but not always unfortunately.
</details>

## 85. How can you create an object instance of a given class using the Reflection API?
<details>
  <summary>Short Answer</summary>

There is a pattern for that called `getDeclaredConstructor()` that gives you a reference on the empty constructor of this class and called `newInstance()` on it.
</details>
<details>
  <summary>Less Short Answer</summary>

The pattern that consists including `newInstance()` directly on the class itself has been deprecated in Java 9 mostly because it does not handle exceptions properly. If your class does not have an empty constructor then this pattern throws a `NoSuchMethodException` exception.

```java
class Box {
    Box(String s) {
        // ...
    }
}

public static void main(String[] args) {
  var c = Box.class;
  var ctor = c.getDeclaredConstructor(String.class);
  Box box = ctor.newInstance("Hello");
  c.newInstance(); // @Deprecated(since="9")
}
```

One last word, you can also get a reference on the other constructors of your class by passing the parameters they take as classes to `getDeclaredConstructor()` method
</details>

## 86. What is the difference between a Collection and a List?
<details>
  <summary>Short Answer</summary>

A List is ordered, a Collection is not
</details>
<details>
  <summary>Less Short Answer</summary>

Ordered means that the order in which you iterate over the elements is stable from one iteration to the other and corresponds to the order in which you added the elements to your list. It is the case for all Lists because that's the specification but it's not the case for `HashSet` for instance and because the HashSet is a collection not all collections have this behavior. Adding elements to a HashSet may change the iteration order all the other elements so it's not even stable from one iteration to the other.

One last word, the consequence is that you can access the elements of your list using an index that wouldn't make sense for our Sets.
</details>

## 87. What is the difference between the `toList()` and collect `Collectors.toList()`?
<details>
  <summary>Short Answer</summary>

Both are terminal operations of the stream API. `Collectors.toList()` producers an Arraylist and `toList()` produces a Non-modifiable List.
</details>
<details>
  <summary>Less Short Answer</summary>

The fact that `Collectors.toList()` producers on ArrayList is actually not specified but it's the case. There are cases where `toList()` is actually more efficient, in a case where you know how many elements your stream is going to process, `toList()` can create an array of the right size up front, where `Collectors.toList()` relies on the automatic growing of your ArrayList.

One last word, the streamed `toList()` method produces a non-modifiable list that accepts null values, not all non-modifiable lists accept them `List.of()` doesn't for instance.
</details>

## 88. Can you compare Integers and Doubles with a Comparator of Numbers?
<details>
  <summary>Short Answer</summary>

Yes
</details>
<details>
  <summary>Less Short Answer</summary>

This is fine because what you are defining is a method that takes two parameters of type Number and it's fine to call it with any extension of number, actually you could use such a comparator to define the comparison between integers and floating point numbers for instance. Such a comparator is also okay to sort any list of integers of floating point numbers because all these types extended Number.

One last word, don't make your comparator a `Comparator<? extends Number>` because in that case you will not be able to call it with any other wrapper types. There is a good reason for that but that will be for another time
</details>

## 89. How can you model the Concurrent tasks in Java?
<details>
  <summary>Short Answer</summary>

You have two interfaces for that `Runnable` and `Callable`
</details>
<details>
  <summary>Less Short Answer</summary>

Both have functional interfaces so you can implement them with lambdas, neither of them take any parameter.

```java
Runnable runnable = () -> {doSomething();};
Callable<Integer> callable = () -> {return anInt();};
```

A Runnable does not return anything and does not throw any exception. A Callable on the other hand can return a value and throw an exception.

Runnable is the only task you can pass to the constructor all the builder of a thread. Callable and Runnable can be passed through an `ExecutorService` or `StructuredTaskScope`.

```java
var thread = Thread.ofVirtual().start(runnable);
ExecutorService service = ...;
service.submit(runnable);
service.submit(callable);
```

One last word, when you submit a task to an ExecutiveService, you get a Future object in return something we will talk more about in the future precisely
</details>

## 90. What is an Annotation?
<details>
  <summary>Short Answer</summary>

An interface with methods on which you can define default values
</details>
<details>
  <summary>Less Short Answer</summary>

```java
@Retention(RetentionPolicy.RUNTIME) // when
@Target({
  ElementType.FIELD,
  ElementType.METHOD,
  ElementType.CONSTRUCTOR
}) // where
@interface Range {
  int begin() default 0;
  int end();
}
```

You can define your own annotations easily with methods that may return default values, along with your annotation you need to define two things where you can add this annotation in your code and when you want to access it. There are currently 12 places where you can add an annotation for instance Fields, Classes, Methods or Parameters are among them then you can declare that you will need to use your annotation at runtime or only when your class is loaded or at compile time.

One last word, at Runtime you need to use the reflection API to get the annotations added to an element of your code, a technique used by many frameworks; Hibernate or SpringBoot just to name a few
</details>

## 91. What is a `? extends T`?
<details>
  <summary>Short Answer</summary>

It is a type called the wild card that has been created to extend a parameter's type by itself with an extension of its parameter
</details>
<details>
  <summary>Less Short Answer</summary>

Suppose you have two types `T` and `U` and `U extends T`, a class parameterized on U does not extend the same class parameterized on T. `Box<U> does not extend Box<T>`

```java
import java.util.List;

static List<Long> convert(List<Number> numbers) {
    return numbers.stream()
            .map(Number::longValue)
            .toList();
}

public static void main(String[] args) {
  List<Double> doubles = List.of();
  
  // DOES NOT COMPILE !!!
  var longs = convert(doubles);
  // Required type: List<Number>
  // Provided: List<Double>
}
```

Look at this convert method, it could accept a list of double. We can fix that with a list of question mark extends number `? extends Number` because list of double extends a list of question mark extend number.

```java
import java.util.List;

static List<Long> convert(List<? extends Number> numbers) {
    return numbers.stream()
            .map(Number::longValue)
            .toList();
}

public static void main(String[] args) {
  List<Double> doubles = List.of();
  
  // OK
  var longs = convert(doubles);
}
```

One last word, this technique is extensively used in a collection framework and in along the world, comparators, consumers, predicates functions their old use wild cards.

```java
public static <T> void sort(List<T> list, Comparator<? super T> c) {}
default Consumer<T> andThen(Consumer<? super T> after) {}
default Predicate<T> and(Predicate<? super T> other) {}
default <V> Function<V, R> compose(Function<? super V, ? extends T> before) {}
```
</details>

## 92. What is a Constructor?
<details>
  <summary>Short Answer</summary>

An element of a class that is called when an instance of this class is built
</details>
<details>
  <summary>Less Short Answer</summary>

Be careful, because the `Constructor` is not a method. It does not have a written type and is not compiled in the same way. You can have several overloads of a constructor in a class, all they need is declare different parameters. Constructors can throw exceptions so if you want to do some validation to prevent corrected objects to be built, you can do that in your Constructor.

One last word, you can write compact constructors in Records which is a very nice and very simple syntax to write constructors that only do some validation, one more reason to use Records wherever you want
</details>

## 93. What is a short-circuit method?
<details>
  <summary>Short Answer</summary>

Several methods from the Stream API are called short-circuit methods
</details>
<details>
  <summary>Less Short Answer</summary>

These method may interrupt the conceptions of the elements of your source. There are 2 intermediate operations `limit()` and `takeWhile()` and 5 terminal operations of `allMatch()`, `anyMatch()` and `noneMatch()` plus `findFirst()` and `findAny()` because elements are processed lazily and one by one by the stream API, short-circuit operations can prevent some elements to be read from your source which may be really bad if you are doing some side effects in your intermediate operations.

One last word, doing side effects in a stream intermediate or terminal operations is always a bad idea. Don't do it
</details>

## 94. What is an Atomic variable?
<details>
  <summary>Short Answer</summary>

A wrapper on a primitive type or a reference with methods to mutate it in a thread safe and efficient way
</details>
<details>
  <summary>Less Short Answer</summary>

The atomic variables are actually mappings of CPU operations also called `CASing` operations. CASing means `C`ompare `A`nd `S`wap. For instance, on atomic integer you can call `increment()` and `get()` that will increment the internal value and return it atomically. This operation is thread safe, it does not rely on synchronization which prevents thread contention.

One last word, atomic references are used to implement two thread safe structures from the collection framework; `ConcurrentSkipListMap` which is a Map and `ConcurrentSkipListSet` which is a Set, all these without any synchronization
</details>

## 95. What is a Record?
<details>
  <summary>Short Answer</summary>

Something you should use all the time
</details>
<details>
  <summary>Less Short Answer</summary>

It is a class that carries some immutable state declared along with its declaration. This state is called the Components of your record. A record cannot extend anything and cannot be extended but it can implement any interface. It cannot declare an instance field, static fields are okay and it can declare any method. The compiler gives you a constructor accesses that you can rewrite yourself and `toString()`, `equals()` and `hashCode()` for free. You can do some validation and deserialization, calls this constructor so no corrupt record in your application.

```java
record Range(int begin, int end) implements Serializable {
    Range {
        if (begin > end) {
            throw new IllegalArgumentException("...");
        }
    }
    int size() {
        return end - begin;
    }
}
```

One last word, use records wherever and whenever you can
</details>

## 96. How can you invoke a method using the Reflection API?
<details>
  <summary>Short Answer</summary>

There is an `invoke()` method in the `Method.class`
</details>
<details>
  <summary>Less Short Answer</summary>

We can get a specific method of a class with the `getMethod()` or `getDeclaredMethod()` of the class named Class. You need to pass the name of the method you want along with the types of its parameters. When you have a method object all you need to do is call the invoke() method passing first the object on which you want to invoke this method and then the arguments needed by this method. We can invoke a private method from outside the class by first calling the `setAccessible(true)` which removes the visibility checks.

```java
import java.lang.reflect.Method;

public static void main(String[] args) {
    var c = String.class;
    Method indexOf = c.getMethod("indexOf", String.class);
    var message = "Hello world";
    var index = indexOf.invoke(message, "world");
    // output: 6
}
```

One last word, you also have another pattern to do that that uses the method and all class but that would be for another time oh
</details>

## 97. What is a ConcurrentModificationException?
<details>
  <summary>Short Answer</summary>

An exception raised when you modify your collection while iterating over it
</details>
<details>
  <summary>Less Short Answer</summary>

Be careful because despite the name, it has nothing to do with concurrent programming. Removing elements from a collection while iterating over it is generally not a great idea. There is a `remove()` method on iterator that you can use just make sure that it is supported by your implementation if what you need is to remove elements using your predicate for instance, you can use the `removeIf()` method that does exactly that.

```java
import java.util.ArrayList;
import java.util.List;

public static void main(String[] args) {
    var list = List.<String>of("1", "2");
    list = new ArrayList<>(list);
    var iterator = list.iterator();
    while (iterator.hasNext()) {
        var s = iterator.next();
        list.remove(s); // Exception in thread "main" java.util.ConcurrentModificationException
        list.removeIf(String::isEmpty);
        if (s.isEmpty()) {
            iterator.remove();
        }
    }
}
```

One last word, some implementations of collection can be okay with removing elements while iterating over them, especially the concurrent ones like `ArrayBlockingQueue` or `ConcurrentLinkedQueue` so be sure to check the javadoc on this one
</details>

## 98. What is a Collector?
<details>
  <summary>Short Answer</summary>

An object provided by the Stream API that you can use to reduce streams using the `collect()` method
</details>
<details>
  <summary>Less Short Answer</summary>

A collector is an implementation of the `Collector` interface, you can implement this interface yourself. You also have a collector's factory class with plenty of pre-built collectors that should cover most of your needs. You can do many things with collectors; you can create any sort of collections or maps, you can group your stream elements using keys and gather them in maps or you can join them in strings of characters. You even have collectors that can map, filter or flatMap the elements of your stream.

One last word, sometimes the stream API uses DownStream Collectors, this is a way to compose collectors but that will be for another time
</details>

## 99. What is a Daemon Thread?
<details>
  <summary>Short Answer</summary>

A Thread
</details>
<details>
  <summary>Less Short Answer</summary>

When you create a thread, you can decide to set its daemon property to true, the JVM will start its shutdown sequence if it does not have any more non-daemon thread running. The thread main for instance that runs your main method is a non-demand thread so when you exit your main method the JVM shuts down. Non-Daeman thread keep your JVM alive that can be created in ExecutorServices for instance so don't forget to shut them down or your JVM will never shut down. 2 examples of the Daemon thread; the ones that are running your Garbage Collector or your Just In Time(`JIT`) compiler.

One last word, you can set the daemon property of a platform thread but a virtual thread is always a daemon thread
</details>

## 100. What is a Race Condition?
<details>
  <summary>Short Answer</summary>

A race condition occurs when two threads are writing and reading the same variable at the same time
</details>
<details>
  <summary>Less Short Answer</summary>

This is a situation you need to take care of because it can put your application in an inconsistent state. Suppose that you are incrementing a simple counter, you first read its value increment it and write it back if two threads are doing that in two different calls of your CPU. They may be reading the same value and what you will see is one incrementation instead of two. To prevent race conditions, you need to guard your variables with synchronization or use atomic variables.

One last word, in Java, race conditions can only happen on the fields of your classes not on local variables. It can be different in other languages
</details>

## 101. How can you check if a class is an extension of another?
<details>
  <summary>Short Answer</summary>

There is a method for that in a `Class.class`
</details>
<details>
  <summary>Less Short Answer</summary>

This method is called `isAssignableFrom()` you call it on a class instance which could represent an interface by the way and pass another class instance as an argument. `isAssignableFrom()` checked if an instance of the argument class you pass can be assigned to a variable of the type you are calling this method on, for instance you can check if you can assign a string object to a variable of type comparable with the following code.

```java
public static void main(String[] args) {
    var v = Comparable.class;
    var checked = String.class;
    boolean b = v.isAssignableFrom(checked);
    // the compiler knows b is true!
    // use it for types unknown
    // at compile time
}
```

One last word, this is a method that you should use with types that you don't know at compile time, if you do then you probably don't need it
</details>

## 102. What is the type `? super T`?
<details>
  <summary>Short Answer</summary>

This type represents all the types that are super types of T
</details>
<details>
  <summary>Less Short Answer</summary>

This is the kind of type you need when you need to define the type of an object that you consume. Suppose that you have a list of polygon objects, you know that all the objects of this list can be cast to the polygon type. Processing them with a consumer of shape will then be okay thus the forEach() method takes a consumer that can consume any type that is a super type of polygon and the same goes for methods that take functions, these functions are declared to take `? super T`

```java
interface Polygon extends Shape {}
List<Polygon> list = ...;
Consumer<Shape> consumer = ...;
list.forEach(consumer); // OK

void forEach(Consumer<? super Polygon>){...}
```

One last word, as this type can be any super type of T, the only type you can assign it to is the `Object` type
</details>

## 103. What does static mean?
<details>
  <summary>Short Answer</summary>

Static can be added on a field or a method declaration, it means that this member is attached to the type not to an instance
</details>
<details>
  <summary>Less Short Answer</summary>

Static fields can be defined on classes and static methods can be added to classes or interfaces because a static member belongs to a class, you should use it directly with the class name, if it is a field all your instances share this field so using immutable static fields usually means trouble. If you invoke a static member with an instance, the compiler will replace that instance with the class, meaning that you can read a static field using a null instance without throwing a `NullPointerException`

```java
public static void main(String[] args) throws Exception {
    Shape shape = null;
    shape.print(); // prints: Hello World
}

class Shape {
    static {
      System.out.println("From static");
    }
    public static void print() {
        System.out.println("Hello World");
    }
}
```

One last word, you can also define static blocks in your class but please stay away from that this is an anti-pattern
</details>

## 104. What is a DownStream Collector?
<details>
  <summary>Short Answer</summary>

A Collector!
</details>
<details>
  <summary>Less Short Answer</summary>

Most of the time, you will create your collectors with one of the factory methods of the `Collector`s class, some of these methods takes a collector as a last parameter called the downstream collector. This collector is used to further process your data for instance the `groupingBy()` collector groups your elements using a key. The downstream collector that you can provide is used to collect these groups so you can put them in a list, a set, you can join them or you can even create another map.

One last word, some factory methods always take a downstream collector. This is the case for mapping, filtering or flatMapping methods. They actually defined intermediate operations that need this downstream collector to model the terminal operation that will process your stream
</details>

## 105. Why is `Thread.stop()` deprecated?
<details>
  <summary>Short Answer</summary>

Because it is unsafe
</details>
<details>
  <summary>Less Short Answer</summary>

Being able to interrupt the thread could lead to several problems in your application. If your thread is holding a synchronization key for instance because it is currently updating some shared in-memory structure, interrupting it would free these keys and expose this structure leaving it in a state that could be inconsistent and the same goes if your thread is holding a system resource that needs to be closed. Not closing that resource properly could lead to a resource leaking, a situation you want to avoid.

One last word, this method has been deprecated in Java 1.2 in 1998 that was a long time ago. It is now throwing an `UnsupportedOperationException` to make sure that you don't call it
</details>

## 106. What does `Comparable` mean?
<details>
  <summary>Short Answer</summary>

It means that you can compare these objects without a `Comparator`
</details>
<details>
  <summary>Less Short Answer</summary>

There are 2 mechanisms in Java to compare objects and tell if one is greater than the other. First, you can create a comparator that takes two objects and return an int and then you can implement the `Comparable` interface that basically does the same, you pass another object that returns an int. This int should be positive if this is greater than other, negative if not and zero if these objects are equal. With a comparator, you can compare objects with another semantic than the one implemented by comparable.

```java
record User(String name, int age) implements Comparable<User> {
  int compareTo(User other) {
    return Integer.compare(this.age, other.age);
  }
}
Comparator<User> cmp = (u1, u2) -> u1.name().compareTo(u2.name());
// or
Comparator<User> cmp2 = Comparator.comparing(User::name);
```

One last word, remember that comparison should be symmetric and transitive, if it is not, you may stumble upon the infamous comparison method violates its general contract error message
</details>

## 107. How can you create a prefilled maps?
<details>
  <summary>Short Answer</summary>

There is a method for that `Map.of()`
</details>
<details>
  <summary>Less Short Answer</summary>

`Map.of()` is super simple to use. Just call it and pass a key, it's value then the next key and its value and again up to 10 entries.

```java
// Up to 10 key / value pairs
var map1 = Map.of(1, "one", 2, "two");
```

Past the 10 entries, you need to change the pattern because you cannot overload this kind of method with a vararg so another method has been added `Map.of()` entries that takes a vararg of entries that you can create with the `Map.entry()`. The map you get is `non-modifiable` and the entry objects are also `non-modifiable`, you cannot pass the same key twice if you do that you will get an exception.

```java
// No Limit
var e1 = Map.entry(1, "one");
var e2 = Map.entry(2, "two");
var e3 = Map.entry(2, "two"); // Exception in thread "main" java.lang.IllegalArgumentException: duplicate key: 2
var map2 = Map.ofEntries(e1, e2, e3);
```

One last word, none of these method except null, neither for the key nor the value know the entry. Really, why would you do that?
</details>

## 108. What is the return type of `max()`?
<details>
  <summary>Short Answer</summary>

An Optional
</details>
<details>
  <summary>Less Short Answer</summary>

Whether you like `Optional` or not or think they are good thing or not, in that particular case this is what you need. Suppose you compute the max of a first stream and then the max of a second stream and then you need to max all the elements of both streams what you expect is that the max of both maxes give you the max of all your elements and it will. Unless, one of the stream is empty if you choose to handle this case by returning null then you cannot handle primitive types and choosing your default value will not work neither `Integer.MIN_VALUE` will not work for instance because you can convert this int to a longer.

One last word, there are several very interesting patterns to process optionals that will make Optionals look like stream but that will be for another time
</details>

## 109. What is a `Future`?
<details>
  <summary>Short Answer</summary>

An object to communicate with the task that is being executed in another thread
</details>
<details>
  <summary>Less Short Answer</summary>

You get a Future object when you submit a Runnable or Callable to an ExecutorService. An ExecutiveService immediately gives you a future object but it will execute your task in another thread sometimes in a future. At this point, you can use this Future to check if your task is done and to get either the result it produced or the exceptions that was thrown. There is an overload of the `get()` method that takes a timeout, this may be safer to prefer this pattern rather than a regular get.

```java
V get(long timeout, TimeUnit unit) throws InterruptedException, ExecutionException, TimeoutException;
```

One last word, starting with Java 21, you can call `state()` that returns running Success, Failed or Cancelled.
</details>

## 110. What does multiple inheritance mean?
<details>
  <summary>Short Answer</summary>

It means trouble
</details>
<details>
  <summary>Less Short Answer</summary>

Multiple inheritance is an object-oriented notion. There are 3 types of inheritance.
- Inheritance of type(`Type Inheritance`) and Java supports multiple inheritance of type, as a class can implement as many interfaces as you need.
- Inheritance of behavior(`Behavior Inheritance`) and Java supports it also. Concrete methods are in inherited from a super class and also from default methods in interfaces and you may run into issues with this one if you implement two interfaces with the same default methods.
```java
interface A {
    default void print() {
        System.out.println("A");
    }
}
interface B {
    default void print() {
        System.out.println("B");
    }
}
class AB implements A, B {
    public void print() { // need to override
        A.super.print(); // specific interface should be defined
    }
}
```
- And the last one is the inheritance of state(`State Inheritance`) that is not supported by Java.

One last word, favor `Object Composition Over Class Inheritance` that's the introduction of `GoF` must read
</details>

## 111. What is the no-arg empty constructor?
<details>
  <summary>Short Answer</summary>

A constructor that the compiler adds to a class when you don't declare any
</details>
<details>
  <summary>Less Short Answer</summary>

If you create a class and you don't provide your own constructor, the compiler will add one for you because every class should have at least one constructor. This constructor does not do anything and does not take any parameter thus its name the `no-arg constructor`. This may be confusing because if you create a constructor later, then this empty constructor is not added anymore and that can create compiler errors somewhere else in your application. Of course, you can still add one by hand to fix that.

One last word, many frameworks that rely on `Reflection` are using this empty no-arg constructor so there are many cases where it is wise to keep it
</details>

## 112. What is Iterable?
<details>
  <summary>Short Answer</summary>

An interface
</details>
<details>
  <summary>Less Short Answer</summary>

This interface is extended by collection so it is actually the base interface of many interfaces of the `Collections Framework`. It has only one abstract method `iterator()` so you can implement it with a lambda expression. All iterables can be used in a `forEach()` pattern and this is very handy. If you already have an iterator in your application, you can use it to create an iterable and then go through all the values of this iterator using your iterable in this forEach pattern.

```java
Iterable<Integer> iterable = () -> itr;
for (int index: iterable) {
  System.out.println("index = " + index);
}
// or
iterable.forEach(System.out::println);
```

One last word, iterable also declares a `forEach()` method so you can also go through the values generated by your iterator using this pattern
</details>

## 113. What does `Thread.interrupt()` do?
<details>
  <summary>Short Answer</summary>

It doesn't do what you think
</details>
<details>
  <summary>Less Short Answer</summary>

`Thread.interrupt()` tries to interrupt your thread in two ways; First, it can make one of your call to throw an exception if your task is blocked on the call to `sleep()`, `wait()`, `notify()` then this method immediately throws an `InterruptedException`, same if you're waiting for a permit() from a `Semaphore` for there are also many cases where if you are waiting for some data on an I/O request for instance and an exception will also be thrown. In all the other cases, your task should regularly call the interrupted method and if it returns true then it is your responsibility to finish your task as soon as possible.

One last word, don't try to handle your threads yourself. There are ExecutorServices and `ForkJoinPool` especially for that
</details>

## 114. What is the first thing that a constructor do?
<details>
  <summary>Short Answer</summary>

It calls another constructor
</details>
<details>
  <summary>Less Short Answer</summary>

This other constructor can be a constructor from the same class or from the super class. If you don't write any call to any constructor then the compiler adds a call to the empty constructor of your super class so if this empty constructor does not exist in a super class then you will get a compile error. You can also call a specific constructor, it can be a call to `this()` that calls a constructor from the same class or a call to `super()` that calls a constructor from the super class. Constructing an object requires that you call all the constructors from object to your class.

One last word, this may be annoying when you need to validate your arguments and it actually may change in a future but that will be for another time
</details>

## 115. What are the 4 fundamental functional interfaces in Java?
<details>
  <summary>Short Answer</summary>

`Consumer`, `Supplier`, `Function` and `Predicate`
</details>
<details>
  <summary>Less Short Answer</summary>

These are the 4 Functional Interfaces from the `java.util.function` package.

- A `consumer` takes an argument and doesn't return anything.
  - ```java
    Consumer<String> consumer = s -> System.out.println(s);
    ```
- A `supplier` doesn't take anything and returns something.
  - ```java
    Supplier<Double> supplier = () -> Math.PI;
    ```
- A `function` takes something and returns something else.
  - ```java
    Function<String, Integer> function = s -> s.length();
    ```
- A `predicate` is a function that returns a Boolean.
  - ```java
    Predicate<String> predicate = i -> i % 2 == 0;
    ```

Then there are a number of variations BiConsumer, BiFunction, BiPredicate that take two arguments. They are also UnaryOperator or BinaryOperator as well as specialization for primitive types for instance IntConsumer.

```java
BiConsumer<String, String> biConsumer = (s1, s2) -> System.out.println(s1 + s2);
BiFunction<String, String, Integer> biFunction = (s1, s2) -> s1.indexOf(s2);
BiPredicate<Integer, Integer> biPredicate = (i1, i2) -> i1 > i2;

UnaryOperator<String> unary = s -> s.toUpperCase();
//UnaryOperator<String> unary = String::toUpperCase;
BinaryOperator<String> binary = (s1, s2) -> s1 + ", " + s2;

IntConsumer intConsumer = i -> System.out.println(i);
// IntConsumer intConsumer = System.out::println;
DoubleSupplier doubleSupplier = () -> Math.PI;
ToIntFunction<String> toIntFunction = s -> s.length();
//ToIntFunction<String> toIntFunction = String::length;
IntPredicate intPredicate = i -> i % 2 == 0;
```

One last word, there is also `Runnable` that does not take any argument and that does not return anything, it fits nicely in this family
</details>

## 116. What is an Enumeration?
<details>
  <summary>Short Answer</summary>

A class with a set of instances declare that `Compile Time`
</details>
<details>
  <summary>Less Short Answer</summary>

Enumerations are interesting when you know that a class can only have a limited number of instances. Enumerations can have a state, even a mutable state, Why would you do that?, and you can declare a constructor for them. Your Enum class is `final` and extends the class Enum so your enumeration cannot extend anything and cannot be extended but it can implement interfaces.

```java
interface IMonth {
    String fetchName();
}
enum Months implements IMonth {
  JANUARY, FEBRUARY, MARCH, APRIL, MAY, JUNE, JULY, AUGUST, SEPTEMBER, OCTOBER, NOVEMBER, DECEMBER;
    public String fetchName() {
        return this.name();
    }
}

enum Month {
  JANUARY(31), ...;
  private final int length;
  Month(int length) {
    this.length = length;
  }
  public int length() {
    return this.length;
  }
}
```

One last word, because you cannot create any more instance of an enumeration at runtime, using enumerations is the preferred pattern to create singleton. You can see examples of that in the naturalOrder() factory method of the comparator interface `Comparator.naturalOrder()`
</details>

## 117. How is `List.sublist()` working?
<details>
  <summary>Short Answer</summary>

It gives you a mutable view of a given list
</details>
<details>
  <summary>Less Short Answer</summary>

It's actually a nifty feature and probably overlooked. First, it's a list so you can use it as such but it's also a mutable view so you can use it to manipulate the first list for instance you can insert a list in another one at a given place by calling sublist() passing the same index for the fromIndex and the toIndex and calling `addAll()` on this view or you can clear a range of indexes from a list with `sublist(...).clear()`

```java
var l2 = List.of(4, 5, 6);
var l1 = List.of(1, 2, 3);

var list = new ArrayList<>(l2);
System.out.println(list);
// > [4, 5, 6]

list.subList(0, 0).addAll(l1);
System.out.println(list);
// > [1, 2, 3, 4, 5, 6]

list.subList(1, 5).clear();
System.out.println(list);
// > [1, 6]
```

One last word, if what you need is to select a range of indexes and don't need the rest of the list anymore then you should copy this sublist because if you don't, you will still have the original list in memory which can be an overhead

```java
var list = List.of(1, 2, 3, 4, 5, 6);
// keeps list in memory
var sub = list.subList(2, 4); // [3, 4]
// keeps only what you need
var sub = List.copyOf(list.subList(2, 4)); // [3, 4]
```
</details>


<details>
  <summary>Short Answer</summary>

A class with a set of instances declare that `Compile Time`
</details>
<details>
  <summary>Less Short Answer</summary>

Enumerations are interesting when you know that a class can only have a limited number of instances. Enumerations can have a state, even a mutable state, Why would you do that?, and you can declare a constructor for them. Your Enum class is `final` and extends the class enum so your enumeration cannot extend anything and cannot be extended but it can implement interfaces.

```java
enum Months {
  JANUARY, FEBRUARY, MARCH, APRIL, MAY, JUNE, JULY, AUGUST, SEPTEMBER, OCTOBER, NOVEMBER, DECEMBER
}

enum Month {
  JANUARY(31), ...;
  private final int length;
  Month(int length) {
    this.length = length;
  }
  public int length() {
    return this.length;
  }
}
```

One last word, because you cannot create any more instance of an enumeration at runtime using enumerations is the preferred pattern to create singleton. You can see examples of that in the natural order factory method of the comparator interface `Comparator.naturalOrder()`
</details>

## 118. How can you create a map to hold 20 elements?
<details>
  <summary>Short Answer</summary>

There is a factory method for that `HashMap.newHashMap()`
</details>
<details>
  <summary>Less Short Answer</summary>

Creating a map with a given capacity is more complex than it seems. Hashmap carries an internal array and when the number of used cells reaches a certain level then the content of the array is copied in a larger array which is costy and this is the reason why it may be interesting to create an array that is large enough up front but then there is some math to do to get this size that has been written in this factory method.

```java
var map1 = HashMap.newHashMap(24); // initialCapacity = 32 => ((int) Math.ceil(24 / (double) 0.75f))
var map2 = LinkedHashMap.newHashMap(36);

// Doesn't do what you need!
var map3 = new HashMap(24); // initialCapacity = 24
```

One last word, be careful because HashMap has also a constructor that takes an int that is a size but this size is actually the size of the internal array which may be too small to store all the key value pairs you have
</details>

## 119. How can you use FlatMap to filter a stream?
<details>
  <summary>Short Answer</summary>

Your `flatMap()` method should return an empty stream when you don't want to pass the corresponding value
</details>
<details>
  <summary>Less Short Answer</summary>

There are cases where filtering a stream may be too complex or too costly. This is the case on this example where you should filter on the fact that analyzing your string should not throw a `NumberFormatException`. The complete code is complex and really not nice. Using a flatMap and returning an empty stream if the result cannot be computed is probably better.

```java
var intsAsStrings = List.of("1", "2", "3");
var intsAsStrings = List.of("1", "2", "3");
var ints = intsAsStrings.stream()
                      .map(s -> Integer.parseInt(s))
                      .toList();
System.out.println(ints);
// > [1, 2, 3]
```

```java
var intsAsStrings = List.of("1", "2", "one", "3");
var intsAsStrings = List.of("1", "2", "3");
var ints = intsAsStrings.stream()
                        .flatMap(s -> {
                          try {
                            return Stream.of(Integer.parseInt(s));
                          } catch (NumberFormatException e) {
                            return Stream.of();
                          }
                        })
                        .toList();
System.out.println(ints);
// > [1, 2, 3]
```

One last word, there is actually another method to do the same thing that will save the construction of this stream object. It's the `mapMulti()` method that was added in the JDK16
</details>

## 120. What does Reentrant mean for synchronization?
<details>
  <summary>Short Answer</summary>

It means that when your thread already has the lock of a synchronized block, it can enter it
</details>
<details>
  <summary>Less Short Answer</summary>

When it needs to enter a synchronized block, your thread asks for the key of the object that is used to guard this block. If the key is not there, your thread is blocked until the key becomes available again. There are cases where you make call a synchronized method from a first synchronized method of the same class or from a subclass and in that case your thread is already holding that key so it can execute this code without having to wait.

```java
class A {
  synchronized void a1() {
    // synchronized on this
    a2();
  }
  synchronized void a2() {
    // synchronized on this
  }
}
class B extends A {
  synchronized void b() {
    // synchronized on this
    a2();
  }
}
```

One last word, the synchronization classes from `java.util.concurent` are also reentrant. This is the case for the `ReentrantLock.class` as its name may suggest
</details>

## 121. What does shallow copy mean?
<details>
  <summary>Short Answer</summary>

It means duplicating an object but not the object this object has references
</details>
<details>
  <summary>Less Short Answer</summary>

There are cases where it makes sense to shadow copy an object and others where it can be actually dangerous: The rule of thumb that will always work is the following if the related object is non-modifiable like a string then there is no need to duplicate it. In that case shallow copy is okay but if your related object is an ArrayList for instance, it means that anyone with a reference to this ArrayList can modify it and thus modify the internal state of your object and most of the time this is not what you want.

One last word, you can protect your objects against that with the defensive copy pattern but that will be for another time
</details>

## 122. What is the `Vector`?
<details>
  <summary>Short Answer</summary>

Something you should not be using anymore
</details>
<details>
  <summary>Less Short Answer</summary>

A vector is an old API from before the `Collections Framework`. This was before Java 2 released in 1998, with Java 2 the Vector class has been refactored to be included in the Collections framework. A vector is `thread safe` but in a very basic way. All its methods are synchronized including `size()` or `isEmpty()` which is actually not that great. If you do not need thread safety, you can safely use ArrayList instead and if you do, well there are better implementations depending on your use case.

One last word, this Vector class has nothing to do with the vector API which gives you access to the cmd parallel computing capacity of your CPU but that will be for another time
</details>

## 123. What is the difference between `Runnable` and `Callable`?
<details>
  <summary>Short Answer</summary>

Both are used to model tasks in concurrent programming
</details>
<details>
  <summary>Less Short Answer</summary>

```java
@FunctionalInterface
interface Runnable {
  void run();
}

@FunctionalInterface
interface Callable<V> {
  V vall() throws Exception;
}
```

A `Runnable` is a task model introduced in the first versions of java. It doesn't take any argument and does not return anything. `Callable` was added in Java 5 in 2004 as part of the `java.util.concurrent` API. A Callable doesn't take any argument but it does return something and can throw an exception. Runnable is the only one that can be passed to thread creation including with the factory methods added in Java 21 where both can be passed to `ExecutorService`s and `ForJointPool`s.

```java
Runnable runnable = ...;
Callable callable = ...;

ExecutorService service = ...;
service.submit(runnable);
service.submit(callable);

ForkJoinPool pool = ...;
pool.submit(runnable);
pool.submit(callable);
```

One last word, `StructuredTaskScope` only accept Callables, we will talk more about that later

```java
StructuredTaskScope scope = ...;
Callable callable = ...;
scope.fork(callable);
// can't pass a Runnable
```
</details>

## 124. Can you create a stream from an Iterable?
<details>
  <summary>Short Answer</summary>

Yes
</details>
<details>
  <summary>Less Short Answer</summary>

There is actually an API to do that. Most of the time you will create streams from collections using the `Collection.stream()` method but sometimes all you have is an iterable in that case creating a collection or an array and then opening a stream on it would be a waste of memory. You can call `StreamSupport.stream(...)` pass a spliterator that you can create directly from your Iterable and then false because you don't want to mess with parallel streams.

```java
Iterable<String> iterable = ...;
Stream<String> stream = StreamSupport.stream(
        iterable.spliterator(),
        false // parallel?
);
```

One last word, in the case your Iterable produces an unlimited amount of data then a stream can handle that with some short-circuit operations where trying to build a collection would just break your application
</details>

## 125. How is `CopyOnWriteArrayList` working?
<details>
  <summary>Short Answer</summary>

Well, as the name suggests it copies its internal array on each write operation
</details>
<details>
  <summary>Less Short Answer</summary>

`CopyOnWriteArrayList` is a thread save list that is interesting if what you have is
mostly read operation. This class works in that way; First, the internal array is duplicated and then mutated within a synchronized block then the internal reference to this array is updated because this reference is volatile reading does not need to be synchronized so no contention on read operation. The major of ahead is the array duplication.

```java
public boolean add(E e) {
    synchronized (lock) {
        Object[] es = getArray();
        int len = es.length;
        es = Arrays.copyOf(es, len + 1);
        es[len] = e;
        setArray(es);
        return true;
    }
}
public E get(int index) {
    return (E) array[index];
}
```

One last word, there is also a `CopyOnWriteArraySet` that actually wraps a `CopyOnWriteArrayList` so same warnings on this one
</details>

## 126. What is the switch statement?
<details>
  <summary>Short Answer</summary>

And old stuff that got some attention recently
</details>
<details>
  <summary>Less Short Answer</summary>

`Switch` used to be a statement that would work on a selector variable that could be an integer type not a long, an Enum or a String of characters. This selector could not be null. It can now be an expression also can accept any object including nulls for this selector and can accept patterns and guarded patterns for the case labels. It can even check for exhaustiveness and can prevent fall through so in one word, it has been fixed and is now much more useful. It could even handle exceptions as case labels in a future.

One last word, switch expressions are now part of what is called Data Oriented Programming in Java but that will be for another time
</details>

## 127. What is the difference between an `Exception` and an `Error`?
<details>
  <summary>Short Answer</summary>

`Exceptions` are for your application, `Errors` are for the JVM
</details>
<details>
  <summary>Less Short Answer</summary>

In many cases you need to handle exceptions explicitly, if your exception is a `RuntimeException` which is an extension of the Exception class then you don't. Errors are mostly used to tell you that something went wrong in a JVM, some of them are thrown when the JVM is loading your classes so even before running them. That's the case for the `ClassFormatError`, `NoSuchMethodError`, `AbstractMethodError` or `ClassCircularityError`.

One last word, here are examples of errors that will put an end to your application `StackOverflowError`, `OutOfMemoryError`. There is even an `UnknownError` but I never saw it to be honest
</details>

## 128. What is a Red Black Tree?
<details>
  <summary>Short Answer</summary>

A data structure implemented by the `TreeMap` class
</details>
<details>
  <summary>Less Short Answer</summary>

`TreeMap` is actually an implementation of `NavigableMap` that extend `SortedMap` and since Java 21 `SequencedMap`. A Red Black Tree is a data structure that stores its element in a binary tree and keeps them sorted using a Nifty Node Reorganization algorithm. TreeMap keeps its key value pairs sorted by key while you're adding or removing them so when you iterate of them they are already sorted.

One last word, on the one hand a Red Black Tree is a very efficient data structure as most of the operations are `log(n)`. On the other hand, it's a reference based data structure so pointer chasing will not play nice with it
</details>

## 129. What are the visibility modifiers for members?
<details>
  <summary>Short Answer</summary>

`private`, `protected` and `public`
</details>
<details>
  <summary>Less Short Answer</summary>

There is also a fourth one which consists in not putting any modifier; `package private`. A private member can only be accessed from the class itself. A public member can be accessed from everywhere and can be limited by your module system. Protected can be accessed from the extending classes and from other classes within the same package. No modifier means that you can access them from the same package.

One last word, without the module system you can create a class in a package from any other jar that can give you access to all the protected and package private members so the two levels you should really rely on are private and public
</details>

## 130. What is a Sequenced Collection?
<details>
  <summary>Short Answer</summary>

An interface added to the Collections Framework
</details>
<details>
  <summary>Less Short Answer</summary>

This interface was added in Java 21 to fill a gap there was between Lists and SortedSets. Sequence collections allow you to ask for the first or last element of a collection and to remove it or add it if the collection is modifiable. You can also ask for a reverse view on the content of the collection.

```java
public interface SequencedCollection<E> extends Collection<E> {
  E getFirst();
  E getLast();

  void addFirst(E e);
  void addLast(E e);

  E removeFirst();
  E removeLast();

  SequencedCollection<E> reversed();
}

```

One last word, you also have `SequenceMap` and `SequenceSet` that extend `SequenceCollection` with a `reverse()` method that returns itself a SequencedSet

```java
public interface SequencedSet<E> extends SequencedCollection<E>, Set<E> {
    SequencedSet<E> reversed();
}
```
</details>

## 131. What does Encapsulation mean?
<details>
  <summary>Short Answer</summary>

It means no public instance fields in your classes
</details>
<details>
  <summary>Less Short Answer</summary>

The internal state of your class should be accessed only through accessors to modify it or to read it. One of the reason is that your code only depends on the public methods of its collaborator objects not on their internal implementation meaning that you can change it without changing their client code. Encapsulation is usually an object concern but you can also apply this principle to apis or libraries that you only depend on using their interface.

```java
class User {
    // private state
    private String name;
    
    // public accessors
    public String getName() {
        return this.name;
    }
    public void setName(String name) {
        this.name = name;
    }
}
```

One last word, even though Records are unmodifiable, you still need to access their internal state through their accessors. There are good reason for that but that will be for another time
</details>

## 132. What is a Component?
<details>
  <summary>Short Answer</summary>

Field of a record
</details>
<details>
  <summary>Less Short Answer</summary>

This definition is very precise, the elements you defined along with your record definition are called `Record Components`. The component word became a Java notion when Record were added to the language. In the reflection API for instance you have a method `getRecordComponents()` on the `Class.class` or when you create an annotation you can state that it can be added on a record component and for that the element type Enumeration that defines all the elements on which you can add an annotation has a value record component.

```java
java.lang.annotation.ElementType.RECORD_COMPONENT;
```

One last word, when you declare a record component, the compiler gives you an accessor for it. It uses it to create an `equals()` and `hashCode()` method as well as a `toString()` method all that for free. Neat!
</details>

## 133. What are the main operations of a Stack or a Queue?
<details>
  <summary>Short Answer</summary>

`peek`, `pop`, `push`
</details>
<details>
  <summary>Less Short Answer</summary>

These 2 data structures are the two simplest data structures you can imagine. `Peek` allows you to check the next available element without removing it. You cannot see the other elements. `Pop` removes it, now you have it and you can do something with it. `Push` adds an element. If it's a Stack then pick will show you the last element that was pushed and if it's a Queue then peek shows you the first element that was pushed maybe some time ago.

```java
interface Queue<E> { }
interface Deque<E> {
  //...
  E peek();
  E pop();
  void push(E e);
}
```

One last word, there are two interfaces to model these `Queue` and `Deque` which stands for `Double Ended Queue` and a number of implementations like a `ArrayDeque` for instance or `ConcurrentLinkedQueue` which is thread safe
</details>

## 134. What is an Entry and how can you create one?
<details>
  <summary>Short Answer</summary>

It is a key value pair in a Map
</details>
<details>
  <summary>Less Short Answer</summary>

This key value pair is modeled by the `Map.Entry` interface. From it, you can read and update the value and you can read the key but you cannot modify it. The easiest way to create a key value pair is to use the `Map.Entry` factory method from the Map interface. It gives you an unmodifiable entry. You can create an unmodifiable map from entries with the `Map.ofEntries()` factory method, be careful because none of these factory methods accept null keys or null values.

```java
Map.Entry<Integer, String> e1 = Map.entry(1, "one");
Map.Entry<Integer, String> e2 = Map.entry(2, "two");

Map<Integer, String> map = Map.ofEntries(e1, e2);
Set<Map.Entry<Integer, String>> set = map.entrySet();
```

One last word, you can also get a Set of the entries of a map with the `map.entrySet()` method. This set has very specific properties but that will be for another time
</details>

## 135. What type of ExecutiveService can you cite?
<details>
  <summary>Short Answer</summary>

`newSingleThreadExecutor()` that creates only one thread in the pool
</details>
<details>
  <summary>Less Short Answer</summary>

This question refers to the factory methods of the `Executors.class`. There are some that you probably need to know `newFixedThreadPool()` and you can pass the number of threads that you want. `newCachedThreadPool() that creates threads on demand can reuse use them but that will let them die after 60 seconds. Some of these factory methods also take a thread factory as an argument that you can use to generate the name of the thread for instance or to decide if they are daemon threads or not.

```java
// a pool with 1 thread
var exec1 = Executors.newSingleThreadExecutor();
// a pool with 5 threads
var exec2 = Executors.newFixedThreadPool(5);
// a pool that let threads die
var exec3 = Executors.newCachedThreadPool();

var factory1 = Thread.ofVirtual().factory();
var factory2 = Thread.ofVirtual().name("custom name").factory();
var factory3 = Thread.ofPlatform().name("custom name").daemon(true).factory();
```

One last word, with the JDK21 you even have a `newVirtualThreadPerTaskExecutor()` that create virtual threads on demand and let them die at the end
</details>

## 136. What is a defensive copy?
<details>
  <summary>Short Answer</summary>

A pattern by which you create a copy of an object when you receive it or when you return it
</details>
<details>
  <summary>Less Short Answer</summary>

It is useful when this object is modifiable like an ArrayList, a HashMap or a plain array for instance. If you don't do this copy someone with a reference to this object will be able to modify it and thus modify the internal state of your object. in a record for instance, if you have an array as a component you need to copy it both in the constructor to make sure that no one has a reference on it and in the accessor for the same reason.

```java
record Country(City[] cities) {
  Country(City[] cities) {
    this.cities = Arrays.copyOf(cities);
  }
  City[] cities() {
      return Arrays.copyOf(cities);
  }
}
```

One last word, you don't need a defensive copy with unmodifiable objects but be careful you need to make sure that they do not have any reference to other modifiable objects
</details>

## 137. What is a for-each loop?
<details>
  <summary>Short Answer</summary>

a syntaxic sugar to iterate over an Iterable
</details>
<details>
  <summary>Less Short Answer</summary>

This syntax works for any iterable that includes all the Collections and the Arrays. Internally the compiler creates an iterator for you and use it to traverse your iterable. You may be thinking that this extra object is an overhead but it can quickly be removed by the JVM through its escape analysis optimization. No one can get a reference to this iterator so in the end the JVM may decide to drop it.

```java
var list = List.of(...);
for(var city: list) {
    //...
}
```

One last word, if what you have is an iterable, you can also use its `forEach()` method and pass your Consumer to it. This forEach method uses a for-each loop internally so it will not make your code any faster but it can make it easier to read

```java
interface Iterable<T> {
  //...
  default void forEach(Consumer<? super T> action) {
    Objects.requireNonNull(action);
    for (T t : this) {
      action.accept(t);
    }
  }
}
```
</details>

## 138. What is the difference between an Enumeration and an Iterator?
<details>
  <summary>Short Answer</summary>

An Enumeration is something you should not be using anymore
</details>
<details>
  <summary>Less Short Answer</summary>

Back in the days a long time ago before the Collections framework was added to the JDK in 1998 that was Java 2, the Enumeration interface was the interface you had to use to iterate over the elements of a Vector, now you have the Collection framework, no reason to use Vector anymore. You can use ArrayList instead or a concurrent collection from `java.util.concurrent` if you need thread safety.

```java
class ArrayList<E> {
    ...
    Iterator<E> iterator() {
        ...
    }
}
```

One last word, as the Java doc says the functionality of this interface is duplicated by the Iterator interface and if you see one, you can call it asIterator() method to use it as an Iterator
</details>

## 139. What is the Diamond Problem in object-oriented programming?
<details>
  <summary>Short Answer</summary>

Something that default methods in interfaces brought to the Java platform
</details>
<details>
  <summary>Less Short Answer</summary>

These problem comes with multiple inheritance of behavior. Before Java 8, Java used to support only the inheritance of type. Class can implement several interfaces. Starting with Java 8, you can have default methods that is behavior in interfaces so if a given class implements two different interfaces that happen to have the exact same default method but are doing two different things then what you have is a diamond problem.

```java
interface A {
  default void m(){
    // ...
  }
}
interface B {
  default void m(){
    // ...
  }
}
class C implements A, B {
  // diamond problem doesn't compile
  @Override
  public void m() {
    //A.super.m();
  }
}
```

One last word, how can you fix that, well the good news is that the compiler can see this problem and will ask you which default method you want to call at compile time
</details>

## 140. What is a compact constructor?
<details>
  <summary>Short Answer</summary>

A syntax that you can use to write the canonical constructor of records in a much simpler way
</details>
<details>
  <summary>Less Short Answer</summary>

The canonical constructor of a record is simply the constructor that takes all its components. You can have other constructors but they need to call this one. You can write this constructor in a compact form where you do not declare its parameters and you don't need to assign the arguments to the fields of your records. It gives you a very clean syntax especially when all you have to do is validate the arguments that you get but you can also do some defensive copy in a compact constructor if this is what you need.

```java
record User(String name) {
  User(String name) {
    this.name = Objects.requireNonNull(name);
  }

  User {
    name = Objects.requireNonNull(name);
  }
}

record Country(City[] cities) {
  Country {
    cities = Arrays.copyOf(cities);
  }
}
```

One last word, records are really great to improve the readability and expressiveness of your code. You can create them on the fly as local records so you should definitely use them everywhere you can
</details>

## 141. What is a Deque?
<details>
  <summary>Short Answer</summary>

A double-ended queue
</details>
<details>
  <summary>Less Short Answer</summary>

There are two interfaces that you should use when you need a Queue or a Stack in Java. Queue and Deque that extends Queue. You can peek, pop or push by both ends of a Deque and it makes it a model for both Stacks and Queues. In Java, Deque defines the two behavior you need when you want to push an item in a full queue or to pop one from an empty queue and these two behaviors are immediately fail with an exception or immediately return true or false if the operation succeeded or failed.

```java
interface Queue<E> {}
interface Deque<E> extends Queue<E> {
    // insert HEAD
    // throws an exception
    void addFirst(E e);
    // immediately returns false
    boolean offerFirst(E e);
    
    // remove HEAD
    // throws an exception
    E removeFirst(E e);
    // immediately returns null
    E pollFirst(E e);
}
```

One last word, deque has an extension; `BlockingDeque` that models concurrency. It adds a third behavior, instead of reacting immediately it can block until your push or your pop can succeed
</details>

## 142. What is a Deep Copy?
<details>
  <summary>Short Answer</summary>

A mechanism to copy an object on all its related objects
</details>
<details>
  <summary>Less Short Answer</summary>

There are 2 ways to duplicate objects Deep copy and Shallow copy. Shallow copy just copies the current object. If this object is referencing more objects, they are not copied. Deep copy visits all the graph of the reference objects and copies them which can be costly because it is hard to know in advance what is the cost of a deep copy, shallow copy is usually the default behavior.

```java
List<E> copyOf(Collection<E> col) {
    if (col /* is non-modifiable*/) {
        return (List<E>)col;
    }
}
```

One last word, if your objects are non-modifiable then there is no need to copy them. You can check the source code of `List.copyOf()` for instance, it first checks if the list is non-modifiable and in that case just returns it
</details>

## 143. What is a ForkJoinPool?
<details>
  <summary>Short Answer</summary>

A pool of threads used for Parallel Streams
</details>
<details>
  <summary>Less Short Answer</summary>

This pool of threads is called the Common Fork-Join Pool and there is only one in your JVM. It is created when your JVM starts and waits for your parallel streams to use it. The ForkJoinPool is named after the algorithm used in parallel streams. First, you split your data set again and again until it chunk you have is small enough to be processed in a reasonable amount of time. That's the Fork phase and then you merge everything to compute the final result that's the Join phase.

One last word, you should be careful with parallel streams, they may be much more costly than what you think. One piece of advice, if you're writing a service bound to run in an application server you should stay away from them
</details>

## 144. What is an EntrySet?
<details>
  <summary>Short Answer</summary>

A Set that contains the key/value pairs of a Map
</details>
<details>
  <summary>Less Short Answer</summary>

You can call `map.entrySet()` to get this Set. It is a Set of `Map.Entry`, the interface that models your key value pairs. This set is actually a view on your map. You cannot add anything to it if you try to do that you will get an exception but you can remove elements from it either directly or through an iterator, doing that remove the corresponding key/value pair from your map.

```java
interface Map<K, V> {
  Set<Map.Entry<K, V>> entrySet();
}

var entries = map.entrySet();
// clears the map
entries.clear()

for (var iterator = map.entrySet(); iterator.hasNext();) {
  var entry = iterator.next();
  if (entry.getKey() % 2 == 0) {
      iterator.remove();
  }
}
```

One last word, if your map is a `SequencedMap` instead of Map then you can call sequenced EntrySet() on it to get a sequence set instead of a regular set
</details>

## 145. What does fall-through mean?
<details>
  <summary>Short Answer</summary>

With no doubt trouble!
</details>
<details>
  <summary>Less Short Answer</summary>

This is something that can happen if you're using switch in your application, unfortunately you don't so there is very little chance that you can see this problem. In case you do the problem is the following suppose you switch on an Enum for instance but forgot to add a break after each label then your code will carry on with the next one which is usually not what you want.

```java
enum Day {
    Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday
}
void main(Day value) {
  switch (value) {
    case Monday, Tuesday, Thursday, Friday -> System.out.println("School");
    case Wednesday, Saturday, Sunday -> System.out.println("Rest"); 
  }
  // > value = Day.Tuesday
  // School
  // Rest
}
void mainWithBreak(Day value) {
  switch (value) {
    case Monday, Tuesday, Thursday, Friday -> System.out.println("School"); break;
    case Wednesday, Saturday, Sunday -> System.out.println("Rest");
  }
  // > value = Day.Tuesday
  // School
}
```

One last word, maybe you will be using switch expressions and statements more and more in the future because it is now part of the Data-Oriented Programming paradigm currently being added to the Java language but that will be for another time
</details>

## 146. What is a Collectors.toMap()?
<details>
  <summary>Short Answer</summary>

A collector to create Maps
</details>
<details>
  <summary>Less Short Answer</summary>

Collectors are objects, you can pass to the `collect()` method of the Stream API. `Collectors.toMap()` takes 2 functions both are applied to the element of your streams. The first one is used to compute the key and the second one to compute the value. In case 2 elements produce the same key then you need to provide a merge function if you don't you will get an exception at runtime. You can also provide a Supplier that will be used to create your empty map useful to create TreeMaps for instance.

```java
Map<Integer, String> map = Stream.of("1", "11", "22", "111")
        .collect(Collectors.toMap(
                s -> s.length(),
                s -> s,
                (s1, s2) -> s1 + s2),
                TreeMap::new
        );
        //.collect(Collectors.groupingBy(s -> s.length()))
```

One last word, you also have the `groupingBy()` collector which adds the element that produce the same key to the same list. Neat.
</details>

## 147. What is a Lock?
<details>
  <summary>Short Answer</summary>

An interface
</details>
<details>
  <summary>Less Short Answer</summary>

It is used to model the object you can use to ensure that only one thread can execute a piece of code at a given time. There are several ways to do that in Java. The first one is the `Synchronized Block`. It has always been there and the second one is the `Lock` interface implemented by the `ReentrantLock` class added in Java 5. The pattern to use this object is to create it then call lock() then use it and release it in a try-finally block to make sure that in case something goes wrong your lock will always be unlocked.

```java
Lock lock = new ReentrantLock();
lock.lock();
//lock.tryLock(1, TimeUnit.SECONDS);
try {
  // only one thread can execute this  
} finally {
    lock.unlock();
}
```

One last word, you can do many more things with locks than with synchronized blocks like trying to lock but with the timeout for instance
</details>

## 148. How can you create a Collection from an Iterable?
<details>
  <summary>Short Answer</summary>

Why would you do that? Are you sure that this is what you need?
</details>
<details>
  <summary>Less Short Answer</summary>

And iterable is something that can produce elements without having to store them in memory all at once so you can process many elements with this pattern with a small memory footprint for instance you can create a stream from this iterable and unless you go distinct() or sorted() on your stream, it will not store anything in your memory so if you are really really sure that this is what you need then here is the pattern.

```java
Iterable<String> iterable = ...;

// process with a stream
Streams.stream(iterable)
    .map(...)
    .filter(...)
    .collect(...)

// are you REALLY REALLY sure?
var list = Streams.stream(iterable).toList();
```

One last word, loading your data in memory can dramatically increase your memory footprint so make sure you need it before doing it
</details>

## 149. What is the filter() method?
<details>
  <summary>Short Answer</summary>

A method to prevent elements from a stream to be passed to the next stage of your pipeline
</details>
<details>
  <summary>Less Short Answer</summary>

A filter() method does not really remove elements from a stream because a stream is an empty object. There is no element in a stream. A stream consumes element from a source, process them one stage at a time and then reduces them. The filter operation takes a predicate as a parameter that decides if a given element can be passed or not.

```java
var ints = Stream.of(1, 2, 3, 4, 5, 6)
        .filter(i -> i % 2 == 0)
        .toList();
System.out.println(ints);
// > [2, 4, 6]
```

One last word, you can also filter using two other operations, `mapMulti()` and `flatMap()` which may be useful if you cannot express your validation as a simple predicate but that will be for another time
</details>

## 150. How is QuickSort working?
<details>
  <summary>Short Answer</summary>

Quickly!
</details>
<details>
  <summary>Less Short Answer</summary>

The first step consists in choosing a pivot. Your best choice is to choose a value that will split your set into two equal parts then you compare all the elements to the pivot, the lesser elements go to the left, the greater to the right and then you rinse and repeat on the two halves of your set again and again and until you have intervals of size 2.

```
8 1 1 2 3 8 7 5 9 5 6 5 6 4 7 4
1 1 2 3 5 5 4 4 5 8 7 8 9 6 6 7
1 1 2 3 5 5 4 4 5 6 6 7 7 8 8 9
1 1 2 3 4 4 5 5 5 6 6 7 7 8 8 9
(# comparisons per step) = N
pivot = 5
```

One last word, How many operations do you need? Well each step consist in N comparison and you divide your set in 2, again and again, until you cannot do it anymore so the number of steps is such that N divided by two power(2^) the number of steps is still greater than one that's n log of n `nlog(n)` you knew that already now you sure
</details>

## 151. What is a Text Block?
<details>
  <summary>Short Answer</summary>

A syntax to write strings of characters
</details>
<details>
  <summary>Less Short Answer</summary>

You open a text block with a triple double quote `"""` followed by a line terminator. Then all the text that follows in your source code is part of the string you're creating until you put another triple double quote that closes your string. A text block usually spans over several lines of your source code, you can add any kind of character in a text block without having to escape them. The blank characters at the beginning of each line are not part of your text they are called `incidental white spaces`.

```java
var textBlock = """
        This is a block of text
        With a second line
        And some <code>"HTML"</code>
        And some blanks at the end  \s
        """;
```

One last word, you can control the start and the end of each line by adding a `\s` character. Text blocks are great you should use them wherever you can
</details>

## 152. How can you loop backward?
<details>
  <summary>Short Answer</summary>

There is a method for that
</details>
<details>
  <summary>Less Short Answer</summary>

It only works if your collection is ordered, meaning that it is in fact a List. Most of the time it is the case because ArrayList is your favorite implementation. There is a `listIterator()` method on List that does not exist on collection and that returns the `ListIterator`. ListIterator extends Iterator so you have the classic called `next()` and `hasNext()` but you also have `previous()` and `hasPrevious()` to iterate backward.

```java
interface List<E> {
  Iterator<E> iterator();
  ListIterator<E> listIterator();
}
interface ListIterator<E> extends Iterator<E> {
  E next();
  boolean hasNext();
  
  E previous();
  boolean hasPrevious();
  
  int nextIndex();
  int previousIndex();
  
  void set(E e);
  void add(E e);
}
```

One last word, you also have a `nextIndex()` and `previousIndex()` methods as well as `set()` an `add()` to set the current element and insert an element through this ListIterator, all this is supported by the ArrayList implementation
</details>

## 153. What is a Semaphore?
<details>
  <summary>Short Answer</summary>

A Lock with several permits
</details>
<details>
  <summary>Less Short Answer</summary>

A classical Lock can give access to the block of code it protects to only one thread at a time. A semaphore can give access to several threads. You can create a semaphore by giving it to number of permits then you can use it to protect a block of code. A thread needs a permit to execute the protector code and if there is none available then it blocks until there is one. Don't forget to release your permit in a finally block. Semaphore are useful when you need to limit the number of threads that can access an external resource.

```java
var semaphore = new Semaphore(4);
semaphore.acquire();
try {
    // your code
} finally {
    semaphore.release();
}
```

One last word, Semaphores can also be fair, meaning that the first thread that was blocked is the first one to be given a permit
</details>

## 154. What is the MethodHandle?
<details>
  <summary>Short Answer</summary>

An object to access the members of an object using Reflection
</details>
<details>
  <summary>Less Short Answer</summary>

There is a caveat in using the Reflection API with the field or method objects. It needs to check access on each invocation and this is quite slow. a MethodHandle is a reference to an existing member of a class but the checks are made when you create the MethodHandle, you can invoke public constructors by getting a reference to it with the `findConstructor()` method, same for public methods with the `findVirtual()` method or public fields with `findGetter()` and `findSetter()`.

```java
class User {
  String name;
  User(String name) {...}
  String name() {...}
}
var lookup = MethodHandles.Lookup();

// findConstructor
var constructorMH = lookup.findConstructor(User.class, MethodType.methodType(void.class, String.class));
var maria = (User)constructorMH.invokeExact("Maria");

//findVirtual
var getterMH = lookup.findVirtual(User.class, "name", MethodType.methodType(String.class));
var name = (String)getterMH.invokeExact(maria);

//findGetter
var fieldReadMH = lookup.findGetter(User.class, "name", MethodType.methodType(String.class));
var name = (String)fieldReadMH.invokeExact(maria);

//findSetter
var fieldWriteMH = lookup.findSetter(User.class, "name", MethodType.methodType(String.class));
var name = (String)fieldWriteMH.invokeExact(maria, "MARIA");
```

One last word, MethodHandles do not give you access to private members from outside of a class for that you need to use the classical Field or Method classes
</details>

## 155. Why should you prefer private fields and accessors?
<details>
  <summary>Short Answer</summary>

Because it is safer
</details>
<details>
  <summary>Less Short Answer</summary>

A private field must be accessed through an accessor, meaning that you can control the access and there are 2 things that you can easily do. The first one is the defensive copy, sometimes you need to protect your internal state from outside modifications even if your field is final it can be a reference to a mutable container that you need to copy when you build your object. And the second one is concurrent access. Fields can be declared `volatile` but it only makes the reference thread safe. You can then guarantee thread-safety using a synchronized block.

```java
public class User {
  private int[] labels;

  User(int[] labels) {
    this.labels = Arrays.copyOf(labels);
  }

  public int labels() {
    return Arrays.compare(labels);
  }
}
```

One last word, by default always use private fields. Always!
</details>

## 156. What is the difference between an Interface and an Abstract Class?
<details>
  <summary>Short Answer</summary>

Well, it's not the same thing.
</details>
<details>
  <summary>Less Short Answer</summary>

There are 2 major differences; First, an Abstract Class has a constructor which is called to construct your final object, it is not the case for an interface and second, an Abstract Class can carry a mutable state which is again not the case for an Interface. This question may sound like a trick question because you can have static and instance method in both abstract classes and interfaces, it is a feature that was added in Java 8 in 2014.

```
Abstract class:
  - constructor
  - mutable state
Interface:
  - no constructor
  - does not carry any state
```

One last word, now you may be wondering when should one use abstract classes or interfaces. By default, prefer interfaces. Why?, well that will be for another time
</details>

## 157. How can you create a directory with Java I/O?
<details>
  <summary>Short Answer</summary>

There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The method is called `createDirectory()`. It is a factory method from the `Files.class` and it takes a Path as a parameter so the pattern is very simple, call `createDirectory()` pass a Path and you're done. You can also pass file attributes that can set the permission you want to set for this directory here is a classical example for a public directory.

```java
Path dir = Path.of("new-dir");
var createdDir = Files.createDirectory(dir);

// permissions
var fileAttributes = PosixFilePermissions.asFileAttribute(PosixFilePermissions.fromString("rwxr-xr-x"));
Path dir = Path.of("new-dir");
var createdDir = Files.createDirectory(dir, fileAttributes);
```

One last word, there is also a `Files.newDirectories()` method that takes the same parameters but that can create any intermediate directory on the path to the directory you want to create. Neat.
</details>

## 158. How is the `map.values()` method working?
<details>
  <summary>Short Answer</summary>

`map.values()` is a mutable view on the values of a Map
</details>
<details>
  <summary>Less Short Answer</summary>

`map.values()` return returns a collection of the values present in your map and this collection is a view on the content of your map that reflects its modifications. This view is also mutable, it supports `remove()` from the collection itself and from an Iterator; `removeAll()` and `retainAll()`. It does not support the addition of new elements and removing a value removes the corresponding key value pair.

```java
Map<K, V> map = ...;

// OK
Collection<V> values = map.values();
var iterator = values.iterator();
iterator.remove();
values.remove(otherValue);
values.removeAll();
values.retainAll(someCollection);
values.clear();

// NOT OK
values.add(...);
```

One last word, if a value is present several times in your map then one of them is removed. It is the first that is found when your implementation iterates over them but it may not be the first that you added to your map.

```java
public static void main(String[] args) {
    // Create a map with duplicate values
    Map<String, Integer> map = new HashMap<>();
    map.put("A", 1);
    map.put("B", 2);
    map.put("C", 3);
    map.put("D", 2); // already added
    map.put("E", 4);

    System.out.println("Original Map: " + map);
    // Original Map: {A=1, B=2, C=3, D=2, E=4}

    // Value to be removed
    int valueToRemove = 2;

    // Remove one occurrence of the value
    Iterator<Map.Entry<String, Integer>> iterator = map.entrySet().iterator();
    while (iterator.hasNext()) {
        Map.Entry<String, Integer> entry = iterator.next();
        if (entry.getValue().equals(valueToRemove)) {
            iterator.remove();
            break; // Remove only one occurrence
        }
    }

    System.out.println("Modified Map: " + map);
    // Modified Map: {A=1, C=3, D=2, E=4}
}
```
</details>

## 159. What is the first thing that the constructor does?
<details>
  <summary>Short Answer</summary>

It calls another constructor
</details>
<details>
  <summary>Less Short Answer</summary>

This constructor can be a constructor from the same class called by `this()` or from a super class called by `super()`. If you don't write any such call explicitly, then the compiler will add one for you. This series of super() calls lands in the Object class. In the case of Records any constructor other than the canonical constructor must call another constructor. In the end this chain of calls must call the canonical constructor.

```java
class User {
    User(String name, int age) {
        super(); // compiler
    }
    User(String name) {
        this(name, 30);
    }
}
```

One last word, you cannot add any instruction before this call to this() or super(). Being able to execute code before this call is actually being discussed and should become a feature, we will talk more about this later
</details>

## 160. How can you create a Stream from an Iterator?
<details>
  <summary>Short Answer</summary>

There is a code pattern for that
</details>
<details>
  <summary>Less Short Answer</summary>

First, you need to create a spliterator from your iterator using the Spliterator factory class and then you need to pass the Spliterator to the StreamSupport factory class. The `Spliterator.UnknownSize()` factory method also take the Characteristics of the Spliterator you want to create. There are several that you can choose from DISTINCT, NONNULL, SORTED for instance. To build your stream you need to tell the API if you're going to use it in parallel or not.

```java
Iterator<String> iterator = ...;
var spliterator = Spliterators.spliteratorUnknownSize(iterator, Spliterator.DISTINCT, Spliterator.NONNULL, Spliterator.SORTED);

var stream = StreamSupport.stream(
        spliterator,
        false // not parallel
);
```

One last word, these Spliterator Characteristics are a very interesting feature of the API that can greatly speed up your stream computations but that will be for another time
</details>

## 161. Why should you not use static initializers?
<details>
  <summary>Short Answer</summary>

Because you can't prevent this code to run
</details>
<details>
  <summary>Less Short Answer</summary>

You can run your application in two context at least; in production and to run your test. Odds are that your production context is not the same as your test context. Suppose you create a logger that logs to a file or database then you need the same file system or the same database. You can play with the configuration files for that but then what you do is not return in your code anymore using dependency injection for instance leads to a code that is much easier to understand.

```java
class User {
  static Logger logger = Logger.getLogger(User.class);
}
// or
class User {
    Logger logger;
    User(Logger logger) {
      this.logger = logger;
    }
}
```

One last word, there are some examples of static initializers in a JDK itself but that's okay because that's the same JDK, whether you're using it to test your application or to run it in a production environment
</details>

## 162. What is a ReadWriteLock?
<details>
  <summary>Short Answer</summary>

A lock that enables parallel reads and blocks on writes
</details>
<details>
  <summary>Less Short Answer</summary>

Locks are used to prevent race conditions. Race Condition occurs when two threads are writing and reading the same field. Will thread B see the value written by thread A? Synchronization achieves that by blocking everything, ReadWriteLock works with 2 locks; one for the read operations and another one for the write operations. The write lock is exclusive, no other lock can be taken when it is active. The read lock on the other hand is not, you can have any number of active read blocks.

```java
ReadWriteLock lock = new ReentrantReadWriteLock();

void read() {
    var readLock = lock.readLock();
    readLock.lock();
    try {
        // as many thread as needed
        // no write, as many reads
    } finally {
        readLock.unlock();
    }
}
void write() {
  var writeLock = lock.writeLock();
  writeLock.lock();
  try {
    // one thread
    // no other write
  } finally {
    writeLock.unlock();
  }
}
```

One last word, of course this is an optimization only if your number of write operations is much smaller than the number of read operations
</details>

## 163. What is the difference between an Iterator and a Spliterator?
<details>
  <summary>Short Answer</summary>

An Iterator is used by Collections, a Spliterator is used by Streams
</details>
<details>
  <summary>Less Short Answer</summary>

Spliterator comes from the contraction of Iterator and split which means that you can split the data and Iterator it's pulling its data from a source. a Spliterator on the other hand sends a consumer with its `tryAdvance()` method and let this source called this consumer. And if there is no more element this tryAdvance() method should return false so Spliterator works on a push model.

```java
interface Spliterator<E> {
    boolean tryAdvance(Consumer<E> consumer);
}
```

One last word, you can actually implement your own Spliterator to create operations on streams like shifting, sliding, zipping or even folding. It's a little tricky but doable
</details>

## 164. How is the `Map.keySet()` method working?
<details>
  <summary>Short Answer</summary>

`Map.keySet()` is a mutable view on the keys of a Map
</details>
<details>
  <summary>Less Short Answer</summary>

`Map.keySet()` is a set of the keys of your map, you can't have duplicates among your keys so that's a set. This view is mutable but not all operations are supported in it. You can delete keys from this set with `remove()`, `removeIf()`, `removeAll()`, `clear()` and `retainAll() and you can also delete element through its iterator but you cannot add elements to it. If you try to do that you will get an UnsupportedOperationException.

```java
Map<Integer, String> map = Map.of(1, "one", 2, "two", 3, "three");
Set<Integer> keySet = map.keySet();
keySet.add(4); // Exception in thread "main" java.lang.UnsupportedOperationException
```

One last word, do not use this Set if what you need is to iterate over the key-value pair of your map because it's inefficient, you have another set for that you can get with `Map.entrySet()`
</details>

## 165. What is a Garbage Collector?
<details>
  <summary>Short Answer</summary>

A wonderful piece of technology that does incredible things for you!
</details>
<details>
  <summary>Less Short Answer</summary>

A Garbage Collector is an element of the Java Virtual Machine that works under the hood and takes care of your memory for you. There are actually several garbage collectors available which you can choose from, you can decide which one you want to use when you launch your application. It is the responsibility of your garbage collector to give you the memory you need to create your objects and to reclaim this memory when you are not using it anymore.

```
Garbage Collector
- One is active at a time
- Several to choose from
- Gives you memory
- Reclaims it
```

One last word, garbage collectors are actually critical to get good performance for your application and they are a lot of investment in this piece of technology. The 2 last one `ZGC` and `Generational ZGC` are doing wonders but that will be for another time
</details>

## 166. What is a Final Class?
<details>
  <summary>Short Answer</summary>

A class that you cannot extend.
</details>
<details>
  <summary>Less Short Answer</summary>

Final is a keyword that you can add on many elements of your source code. If you add it on the declaration of your class and someone tries to extend this class then the compiler will generate an error. There are elements that you can create in Java that are compiled as final classes this is the case for `Enums` compiled as a final class that extends `java.lang.Enum` and the case for Records also compiled as a final class that extends `java.lang.Record`

```java
final class CannotBeExtended {}

// compiled as a final class that extends java.lang.Record
record Point(int x, int y) {}
```

One last word, instead of forbidding the extension of your class, you can also control it by making it `sealed` and publishing the list of classes that can extend it. It works really well especially in conjunction with the switch on types but that will be for another time
</details>

## 167. How can you join the elements of a Collection of Strings?
<details>
  <summary>Short Answer</summary>

There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

You can use the `join()` method of the String class that takes a delimiter and an Iterable. It can also take a vararg if you don't need the delimiter, you can still pass an empty string to this method call. You should really use this pattern because it has been carefully optimized to make sure that it is as fast as possible and much faster than any StringBuilder based pattern that you may be using. You can check the source code to get a hint at it.

```java
var joined = String.join("one", "two", "three");
System.out.println(joined);
// > one two three

var strings = List.of("one", "two", "three");
var joiner = new StringJoiner(" ", "{", "}");
string.forEach(joinder::add);
System.out.println(joinder);
// > {one two three}

var ints = List.of(1, 2, 3);
var joined = ints.stream()
        .map(Object::toString)
        .collect(Collectors.joining(" "));
System.out.println(joined);
// > 1 2 3
```

One last word, there are other patterns that you may want to check. One is based on the use of the StringJoiner class that can take a prefix and a suffix, as well as the `Collectors.joining()` collector which can be useful if you need to map your elements before joining them
</details>

## 168. What does volatile mean?
<details>
  <summary>Short Answer</summary>

It has to do with concurrency and race conditions
</details>
<details>
  <summary>Less Short Answer</summary>

Volatile is a keyword you can use when declaring a field and you should use it when there is a possibility of race condition on this field that is several threads can read and modify this field. Declaring a field volatile ensures that a thread reads the last value that was return to this field even if this write occurred in another thread. The exact rule is the following a synchronized or volatile read always returns the last value written by a synchronized or volatile write.

```java
class User {
    volatile String name;
    void upperCase() {
        name = name.toUpperCase();
    }
    String name() {
        return this.name;
    }
}
```

One last word, this definition is actually the definition of the happens-before link between read and write operations but that will be for another time
</details>

## 169. How can you generate random numbers?
<details>
  <summary>Short Answer</summary>

There is an interface for that.
</details>
<details>
  <summary>Less Short Answer</summary>

If what you need is just a simple series of random numbers, you can use the `java.util.Random` class. Starting with the JDK 17, random generators implement the Random Generator interface that models what a random generator can do. Basically, you can generate series of any primitive types, evenly distributed or that follow a Gaussian distribution: You can ask for one element at a time with the `nextXXX()` methods or you can generate streams.

```java
import java.util.random.RandomGenerator;

var random = new Random(314L);
var d = random.nextDouble();
var i10 = random.nextInt(0, 10);
LongStream stream = random.longs();

String algorithm =
// L32X64MixRandom
// L64X128StarStarRandom
// L64X128MixRandom
// L64X256MixRandom
// L64X1024MixRandom
// L128X128MixRandom
// L128X256MixRandom
// L128X1024MixRandom
// Xoroshiro128PlusPlus
// Xoroshiro
// Xoshiro256PlusPlus
var random = RandomGenerator.of(algorithm);
```

One last word, if you are working in cryptography or if you need a specific random number generator then you need to check the documentation of the `java.util.random` page that gives you all the detail of the algorithms available in the JDK.
</details>

## 170. What is a Supplier?
<details>
  <summary>Short Answer</summary>

A functional interface
</details>
<details>
  <summary>Less Short Answer</summary>

The Supplier interface models lambdas that do not take any parameter and return something. These lambdas are very useful when you need to model the construction of an object. Suppose that you need to log a message or to throw an exception but this message or this exception is expensive to create. If you pass this argument then it will be created when you call your method even if this method decides not to use it. This can be the case if your log level is not the right one or if there is no need to throw this exception, in that case you can pass a supplier that can create this message or this exception. If the method needs to create it then it can call the get method of this supplier.

```java
@FunctionalInterface
public interface Supplier<T> {
    T get();
}

Supplier<MyAppException> supplier = () -> new MyAppException();
// it could be empty
Optional<String> optional = ...;
var value = optional.orElseThrow(supplier);

class Optional<T> {
  Throwable orElseThrow(Supplier<Exception> supplier) {
      if (isPresent()) {
          return this.value;
      } else {
          throw supplier.get();
      }
  }
}
```

One last word, suppliers are very useful, you should use them wherever you can
</details>

## 171. How can you join the elements of a Stream of Strings?
<details>
  <summary>Short Answer</summary>

There is a Collector for that.
</details>
<details>
  <summary>Less Short Answer</summary>

You can call `collect()` on your stream and pass the `Collectors.joining()` collector to this method. This joining() factory method has several overloads; the first one doesn't take any parameter and joins all the strings of your stream. The second one takes a separator that is inserted between each element and the third one takes a separator a prefix and a suffix and yes these last two handle empty streams or singletons properly.

```java
var ints = Stream.of("one", "two", "three");
ints.collect(Collectors.joining());
// > onetwothree

ints.collect(Collectors.joining(", "));
// > one, two, three

ints.collect(Collectors.joining(", ", "[", "]"));
// > [one, two, three]
```

One last word, be careful because this collector works only on Streams of Strings, if you pass it to a stream of objects for instance you will get a compiler error
</details>

## 172. What does transient mean?
<details>
  <summary>Short Answer</summary>

It is used to prevent a field to be serialized.
</details>
<details>
  <summary>Less Short Answer</summary>

Serialization consists in saving a root object along with all the graph of objects it points to, to a binary stream that can be saved to a file or send to the network. You can then recreate all this graph on another machine. Sometimes your object has references to elements that are sensitive or system dependent like files or network connections and you don't want these elements to be serialized, well that's where you can use the transient keyword. Add it on the field and this field will not be serialized.

```java
// You don't want to expose securityKey
class Message {
    String message;
    transient String securityKey;
}
```

One last word, serialization used to be a great idea when Java was created but it brings many issues including security issues so now you should stay away from that
</details>

## 173. How does the forEach() method work?
<details>
  <summary>Short Answer</summary>

It iterates over the elements of an iterable and pass them to a Consumer.
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually 3 such methods; one on the Iterable interface and another one on the Stream interface that both take a Consumer and the third one on the Map interface that takes a BiConsumer. This method iterates over the elements of the iterable or the stream or over the key-value pairs of your map and passes them one by one to the consumer you pass as an argument. In the case of maps the BiConsumer accepts the key and the value of each of your key-value pairs.

```java
var map = Map.of(1, "one", 2, "two", 3, "three");
map.forEach((key, value) -> System.out.println(key + "::" + value));
/*
> 1::one
> 2::two
> 3::three
*/
```

One last word, apart from printing the content of a collection or a map, doing side effects in your Consumer is most of the time a bad idea. Try to use Streams instead of doing side effects
</details>

## 174. What is the difference between a Lock and a Semaphore?
<details>
  <summary>Short Answer</summary>

A Lock is an interface, a Semaphore is a class.
</details>
<details>
  <summary>Less Short Answer</summary>

Yes, but that's not the point. Locks and Semaphore are doing the same kind of things, locks can hold only one permit and the Semaphore for can hold as many as you need and it's still not the point, the biggest difference is that the lock may enforce that the thread that's releases the lock is the same as the thread that acquired it and it is the case for the ReentrantLock implementation, whilst the Semaphore explicitly states that the thread that releases a permit can be a different thread than the one that acquired it.

```java
var semaphore = new Semaphore();
semaphore.acquire();

// in some other thread
semaphore.release(); // also OK
```

One last word, this feature is very useful, it may allow you to unlock systems from the outside just by releasing permits from any other thread
</details>

## 175. What is the difference between Enum and Enumeration?
<details>
  <summary>Short Answer</summary>

Enumeration is an interface, Enum is a class. The only common elements between both is the first 4 letters of their name.
</details>
<details>
  <summary>Less Short Answer</summary>

Enumeration is an old stuff that you should not be using anymore. It's an interface that has been superseded by iterator when the collection framework was added to the JDK that was Java 2 1998. Enum is a great addition of the JDK 5 that allows you to control the instances of a given class. If you have only one instance, it gives you a singleton and Enum's are the preferred pattern to create singleton.

```java
enum SomeDays {
    SATURDAY(4), SUNDAY(5);
    int hours;
    SomeDay(int hours) {
        this.hours = hours;
    }
    int hours() {
        return this.hours;
    }
}

// Obsolete interface
interface Enumaration<E> {
    // Some obsolete methods
    // The only useful method
    Iterator<E> asIterator();
    
}
```

One last word, Enums are great, they can have methods, states and even custom constructors. Enumerations well just forget about that
</details>

## 176. What is a preview feature?
<details>
  <summary>Short Answer</summary>

A way to test upcoming features of the JDK before they become final.
</details>
<details>
  <summary>Less Short Answer</summary>

It's not just about testing, it's also about providing feedback so if you spot a bug or think about an improvement then you can go to the mailing list and talk about it. We can even get answers from the people who actually wrote the feature. You can find the right mailing list in a JEP that describes the feature. Preview features need to be activated to be used so no risk of using them by accident, usually you will activate them in your IDE.

One last word, be aware that a preview feature may change before becoming final. It can even be dropped so avoid using them in your application unless you really know what you're doing
</details>

## 177. How can you reduce a Stream?
<details>
  <summary>Short Answer</summary>

There are several method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Reducing a stream means combining all the elements produced by the streams into one final element that can be of a different type. There are 3 `reduced()` methods on the stream interface and 2 `collect()` methods that are reducing in a mutable container. IntStream, LongStream and DoubleStream have only 2 `reduce()` and 1 `collect()` but they have a `sum()`, a `min()` and a `max()` and also a nifty summary `statistics()` method that does the max(), the min(), the count(), the average() all in one pass over your data.

One last word, some reduced methods return an optional and there is a very good reason for that but that will be for another time
</details>

## 178. How is HashSet working?
<details>
  <summary>Short Answer</summary>

It wraps a HashMap.
</details>
<details>
  <summary>Less Short Answer</summary>

HashSet needs to store objects that are different and refuse to add an object that it already contains. It uses an internal HashMap for that, it adds your object to this HashMap and put them as the keys of the map associated to a dumb value called `PRESENT` in a source code. One consequence is that you should absolutely not mutate the state of an object once you have added it to a HashSet if you do that your set will not work properly.

```java
class HashSet<E> {
  HashMap<E, Object> map;
  static final Object PRESENT;
  boolean add(E e) {
      return map.put(e, PRESENT);
  }
}
```

One last word, if you have a lot of objects to add to a Set, try to create it with the right size up front. There is a factory method for that.
</details>

## 179. What is JShell?
<details>
  <summary>Short Answer</summary>

A REPL.
</details>
<details>
  <summary>Less Short Answer</summary>

REPL stands for `R`ead `E`valuate `P`rint `L`oop. It's actually a command line tool that you can use to quickly write snippets of code and test them: You can launch it with the command JShell that can take a bunch of options by the way you can see them by typing `jshell` and then you can create variables, call methods, create records and experiment with any feature. You can even activate the preview feature in jshell so you can also experiment with them.

```shell
$ jshell
| Welcome to JShell -- Version 21
| For an introduction type: /help intro

jshell> record Message(String content){}
| Created record Message
jshell> var m = new Message("Hello")
m ==> Message[content=Hello]
jshell>
```

One last word, you can even write your Java code on several lines with jshell which is very handy to create complex records for instance

```shell
$ jshell
| Welcome to JShell -- Version 21
| For an introduction type: /help intro

jshell> record User(String name) {
 ...>   public User { 
 ...>     Objects.requireNonNull(name); 
 ...>   } 
 ...> }
 | created record User
 jshell> var mary = new User("Mary")
 mary ==> User[name=Mary]
 jshell>
```
</details>

## 180. What is the difference between Comparator and Comparable?
<details>
  <summary>Short Answer</summary>

A Comparator can compare two objects, a Comparable can compare itself to another objects.
</details>
<details>
  <summary>Less Short Answer</summary>

Both are interfaces. Comparable defines a method that receives another object from the same class so a comparable object can compare itself to some other object. Comparator is also an interface it defines a method that receives two objects of the same type, these objects can be both Comparable but a Comparator can implement a different comparison.

```java
interface Comparator<E> {
  int compare(E e1, E e2);
}
interface Comparable<E> {
  int compareTo(E other);
}
```

One last word, unless you really need it don't implement your comparators yourself. Check the Comparator interface, first there are plenty of methods; factory methods and default methods that you can use for that
</details>

## 181. What is the difference between the reduce() method and the collect() method?
<details>
  <summary>Short Answer</summary>

They don't work the same
</details>
<details>
  <summary>Less Short Answer</summary>

These methods are methods from the Stream API. reduce() consist in applying a reduction operation on the elements consumed by your Stream. This operation is modeled by a `BiFunction` that should be associative. collect() reduces your element in a mutable container. Typically, a collection or a map. Stream<T> has a method collect() that takes a Collector as a parameter, whereas specialized streams do not. That's for type reasons, there is no specialized collector.

```java
import java.util.ArrayList;
import java.util.stream.Collectors;

var ints = Stream.of(1, 2, 3, 4, 5);
var sum = ints.reduce(0, (i1, i2) -> i1 + i2);
// > 15
var sum = ints.collect(Collectors.toList());
// > [1, 2, 3, 4, 5]

var list = ints.collect(ArrayList::new);
//var list = ints.collect(ArrayList::add);
//var list = ints.collect(ArrayList::addAll);
```

One last word, some reduce() methods return an Optional, and sometimes the corresponding collectors does the same but not always. That's the case for the summarizing collectors but that will be for another time
</details>

## 182. What is the vararg?
<details>
  <summary>Short Answer</summary>

An Array
</details>
<details>
  <summary>Less Short Answer</summary>

A vararg is a feature of the language that allows you to pass zero or more elements to a method, you declare your method in that way with the 3 dots and then you can call it with any number of strings. There are 2 constraints with vararg; first, you can only use one vararg per method and second this vararg parameter should be the last of your parameters. No parameter is allowed after a vararg, your compiler will tell you that. In your method this vog is an array by the way you can also pass an array to a method that declares the vararg.

One last word, you can also use vararg with constructors and because you can pass an array you should still use a defensive copy with vararg
</details>

## 183. How should you close an I/O resource?
<details>
  <summary>Short Answer</summary>

You should call it `close()` method
</details>
<details>
  <summary>Less Short Answer</summary>

The only safe way that guarantees that this method is called in all circumstances is to open your I/O resources in a try with resources statement, in that way even if an exception is interrupting your normal process, your close() method is called when your program exits the try block.

```java
try (
    var writer = Files.newBufferedWriter(path);
    var printer = new PrinterWriter(writer);
) {
    ...
} catch(Exception e) {
    ...
}// closes printer then writer


interface AutoCloseable {
    void close() throws Exception;
}
```

One last word, you can use any object that implements AutoCloseable with a try with resources pattern and to implement this interface you just need to create a close() method so creating your own AutoCloseable object is actually very simple, you should definitely use these patterns in your applications
</details>

## 184. What is the difference between a Fork-Join Pool and an ExecutorService?
<details>
  <summary>Short Answer</summary>

ExecutorService is an interface, Fork-Join Pool is a class
</details>
<details>
  <summary>Less Short Answer</summary>

There are many implementations of ExecutorService and Fork-Join Pool is, by the way, one of them. There is one point worth mentioning, with CachedThreadPool and FixedThreadPool available from the `Executors` factory class, your task are stored in a single waitlist where the threads can take them. In a Fork-Join Pool, there is one waitlist per thread and the pool implements the work-stealing pattern so that the thread can steal a task from another waitlist in case its own is empty.

```java
var fixedES = Executors.newFixedThreadPool();
var cachedES = Executors.newCachedThreadPool();
```

One last word, as of now, there are two Fork-Join Pools used by the JVM. One to run your parallel streams and another one to run your virtual threads
</details>

## 185. What is a Spliterator?
<details>
  <summary>Short Answer</summary>

An interface
</details>
<details>
  <summary>Less Short Answer</summary>

This interface models the way you can connect a stream to a source of data. The name comes from `Iterator` and `split` which is a feature used by Parallel Streams. The spliterator interface is not so easy to implement. You have 4 methods to implement and 4 more default methods that you can redefine. The first four are `trySplit()`, `estimateSize()`, `characteristics()` and `tryAdvance()` which is the one called to get the elements one by one. And the 4 default methods are `getExactSizeIfKnown()`, `forEachRemaining()`, `hasCharacteristics()` and `getComparator()`.

```java
public interface Spliterator<T> {
    boolean tryAdvance(Consumer<? super T> action);
    long estimateSize();
    int characteristics();
    Spliterator<T> trySplit();

    default void forEachRemaining(Consumer<? super T> action) {
        do { } while (tryAdvance(action));
    }
    default long getExactSizeIfKnown() {
        return (characteristics() & SIZED) == 0 ? -1L : estimateSize();
    }
    default boolean hasCharacteristics(int characteristics) {
        return (characteristics() & characteristics) == characteristics;
    }
    default Comparator<? super T> getComparator() {
        throw new IllegalStateException();
    }
}
```

One last word, understanding how all this is working can be very interesting for your application but that will be for another time
</details>

## 186. How can you get an instance of a Class?
<details>
  <summary>Short Answer</summary>

There are actually 4 ways to do that, at least, depending on what you have
</details>
<details>
  <summary>Less Short Answer</summary>

If what you have is an object, then you can call `getClass()` on it which is also working for arrays. Second, you can use the `.class` syntax that works for object types and primitive types. If what you have is the name of a class you can call `Class.forName()` and pass it as a parameter. It also works with Arrays. To get the class instance that represent a primitive type, you can also use the TYPE constant defined in all the wrapper types. And starting with the JDK 22, you can get the class that represent a primitive type with the method `Class.forPrimitiveType()`

```java
var s = "one";
Class<?> s1 = s.getClass();

var ints = new int[]{1, 2, 4};
Class<?> c2 = ints.getClass();

// Or
Class<?> c3 = String.class;
Class<?> c4 = boolean.class;

// Or
Class<?> c4 = Class.forName("java.lang.String");
Class<?> c5 = Class.forName("[I");

// Or
Class<?> c6 = Long.TYPE;
Class<?> c7 = Class.forPrimitiveType("long");
```

One last word, you can also get classes from other classes with `getSuperClass()` or `getInterfaces()`
</details>

## 187. What does it mean to capture a variable?
<details>
  <summary>Short Answer</summary>

It means that you have a local class that references a variable from its enclosing method
</details>
<details>
  <summary>Less Short Answer</summary>

Starting with the JDK 8, local classes can capture final variables. These variable can also be effectively final which means that the compiler added the `final` keyword for you. It is only possible if you do not modify this variable in your code. Odds are that you will do that with Lambda expressions and in that case this Lambda is called the capturing lambda.

```java
var limit = 10;
Predicate<String> shorter = s -> s.length() < limit;

// Error
var limit = 10;
limit++;
Predicate<String> shorter = s -> s.length() < limit; // ERROR
```

One last word, there is a very good reason why Lambda Expressions can only capture final variable that is values and not modifiable variable that has to do with concurrency but that will be for another time
</details>

## 188. What is Serialization?
<details>
  <summary>Short Answer</summary>

A way to save graphs of objects in files or to send them over the network.
</details>
<details>
  <summary>Less Short Answer</summary>

Serialization used to be one of the killer features of the Java platform. It turns out that now this situation changed. There are several security problems with it. For instance, deserializing an object does not call any of its constructors, thus bypassing any validation rules and so it can be used by some malicious code to inject corrupted objects in your application.

One last word, there are several ways to protect your application against that. First you can use records. Deserialization calls the canonical constructor of records, and then you can use deserialization filters at the JVM level but that will be for another time.
</details>

## 189. What does happens-before mean?
<details>
  <summary>Short Answer</summary>

It has to do with the concurrency.
</details>
<details>
  <summary>Less Short Answer</summary>

There are several references to happen-before links in the JavaDoc, for instance the Future interface tells you that the actions taken by the asynchronous computation happen-before actions following the corresponding `future.get()`. A problem may occur if you modify your variable and that this variable is read by another thread. Each thread operates on its own CPU cache. You need a special operation to make sure that the modification you made is visible from all the other CPU caches and this special operation is triggered by the fact that the happen-before link exists between the write operation and the read operation.

One last word, your only source of information should be the Chapter 17 of the Java language specification
</details>

## 190. When can you use finalize()?
<details>
  <summary>Short Answer</summary>

Never
</details>
<details>
  <summary>Less Short Answer</summary>

Never. Any code you put in finalize is most of the time buggy, useless or both. Don't try to have the garbage collector by clearing your collections or your map. First, the garbage collector is smart enough to do it itself and second, you may have race conditions in this code that may lead to NullPointerException among other nasty bugs. Don't close your resources in finalize because they may never be closed, prefer the try with resources pattern which is much safer.

One last word, as of now finalize() is deprecated for removal. Maybe it will stay there, but at some point the garbage collector will not call it anymore so stop overriding this method. 
</details>

## 191. How can you skip elements in a Stream?
<details>
  <summary>Short Answer</summary>

There is a method for that
</details>
<details>
  <summary>Less Short Answer</summary>

You can call `skip()` on a stream and pass the number of elements you need to skip as an argument. That being said, there are several caveats you need to be aware of. For instance, skipping elements only makes sense for ordered stream. If you stream a list or the lines of a text file, then calling `skip(2)` skips the first 2 elements of your list or the first two lines of your text. Skipping elements on a non-ordered stream leads to unpredictable results.

```java
// Ordered
var ints = List.of(3, 4, 5, 1, 2);
var skipped = ints.stream().skip(3).toList();
// [1, 2]

// Non-ordered
var ints = Set.of(3, 4, 5, 1, 2);
var skipped = ints.stream().skip(3).toList();
// [2, 3]
```

One last word, skipping may be costly to call on parallel streams because you may need to have inter-thread communication to track the first elements you want to skip and there is another overhead in doing that
</details>

## 192. What is an Anonymous Class?
<details>
  <summary>Short Answer</summary>

A class that does not have a name.
</details>
<details>
  <summary>Less Short Answer</summary>

The syntax allows you to create the class and its instance at the same time. It's useful when you need to quickly implement an interface or extend a class in your code. There are cases where an anonymous class can be written as a `lambda` but not always. A lambda implements a Functional Interface and an anonymous class can extend anything. You cannot create a constructor in anonymous class, but you can use an instance block if you need to do some initialization.

```java
var counter = new Object() {
    private int count = 10;

    void inc() {
        count++;
    }
};
counter.inc();
System.out.println(counter.count);
// > 11
```

One last word, you can use anonymous classes in conjunction with the `var` keyword, which give you access to the associated non-denotable type but that will be for another time
</details>

## 193. How can you read the Gzip compressed file?
<details>
  <summary>Short Answer</summary>

There is a class for that.
</details>
<details>
  <summary>Less Short Answer</summary>

This class is the `GZIPInputStream` and it takes another input stream as a constructor argument so it's actually a decoration on another input stream. Along with `GZIPOutputStream`, this class allows you to read and write data compressed in the gzip format. Note that, the gzip algorithm supports streaming, meaning that you can get the uncompressed data while you are reading the compressed stream. You can do that with the different `read()` methods available.

```java
try (
    var is = Files.newBufferedInputStream(path);
    var gzis = new GZIPInputStream(is);
) {
    ... = gzis.read(...);
}
```

One last word, Java I/O also supports the ZIP file format, which allows you to compress directory trees but that will be for another time
</details>

## 194. What is a LinkedHashSet?
<details>
  <summary>Short Answer</summary>

A Set with linked elements.
</details>
<details>
  <summary>Less Short Answer</summary>

This set maintains links between its element so that it maintains the iteration order. I f you add C,A,B,B in a HashSet,   the second B is not added and if you iterate over the elements of the set, you will get A,B,C because a HashSet does not maintain in the order of its elements. If you do the same with LinkedHashSet, you will get C,A,B because LinkedHashSet does what is needed to maintain this order. 

```java
var set1 = Set.of(10, 20, 30, 40, 50);
// > [30, 40, 50, 10, 20] -> will vary

var ints = List.of(10, 20, 30, 40, 50);
var set2 = new HashSet<>(ints);
// > [50, 20, 40, 10, 30] -> stable

var set3 = new LinkedHashSet<>(ints);
// > [10, 20, 30, 40, 50] -> stable
```

One last word, starting with the `JDK 21` LinkedHashSet implements `SequenceSet` which brings new methods like direct access to the first and last element of the SequenceSet and a `reversed()` method
</details>

## 195. What is an Intermediate Collector?
<details>
  <summary>Short Answer</summary>

A collector
</details>
<details>
  <summary>Less Short Answer</summary>

The Collectors Factory class gives you a bunch of pre-made, ready-to-use collectors,  and some of the factory methods models Stream intermediate operations like mapping, filtering or flat mapping. These are called intermediate collectors but then there is a problem because a Collector models a terminal Stream operation so these Factory methods also take another collector to compose the mapping operation for instance with this other collector. You can then create complex Collector compositions ending with a terminal collector like `toList()` or `counting()`

```java
var toList = Collectors.toList();
var counting = Collectors.counting();

var mapping = Collectors.mapping(s -> s.length(), toList);
var filtering = Collectors.mapping(s -> s.length() < 5, counting);
```

One last word, The Collector API is quite complex but also very powerful. You should definitely check it out and we will talk more about it in the future
</details>

## 196. What is the HashTable?
<details>
  <summary>Short Answer</summary>

Something you should not be using anymore.
</details>
<details>
  <summary>Less Short Answer</summary>

HashTable was created in the early days of the JDK before the introduction of the Collections framework. The implementation is very similar to `HashMap`, apart from the handling of Hash Collision which is not as efficient and from the fact that all the map methods are synchronized, so if you do not need synchronization HashMap is always a better choice and if you do then `ConcurrentHashMap` is also a better choice.

```java
// DON'T
var table = new Hashtable<>();

// not concurrent
var map = new HashMap<>();

// concurrent
var concurrentMap = new ConcurrentHashMap<>();
```

One last word, be careful because HashTable does not support null values and if you try to put a null key you will get a `NullPointerException`. HashMap supports null keys and null values, even if it may not be the greatest idea

</details>

## 197. What is the Consumer?
<details>
  <summary>Short Answer</summary>

A functional interface
</details>
<details>
  <summary>Less Short Answer</summary>

This functional interface models a Lambda that takes a single parameter and does not return anything. The Consumer is what you pass to the `forEach()` method that you have on the streams and the collections. You can compose consumers thanks to `andThen()` default method on the consumer interface so you can create one consumer from two others just by calling `print.andThen(log)` for instance

```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
}

var stream = Stream.of(1, 2, 3);
stream.forEach(s -> System.out.println(s));

Consumer<String> print = s -> System.out.println(s);
Consumer<String> log = s -> Logger.info(s);
Consumer<String> printThenLog = print.andThen(log);
```

One last word, the `java.util.function` package also gives you a `biConsumer` that takes two parameters instead of one and specialize consumers: `intConsumer`, `LongConsumer` and `DoubleConsumer`

</details>

## 198. How can you read chars from a binary stream?
<details>
  <summary>Short Answer</summary>

There is a class for that
</details>
<details>
  <summary>Less Short Answer</summary>

The class is `InputStreamReader` which extends `Reader` so it can read characters and that takes an InputStream as a constructor argument so InputStreamReader decorates an existing InputStream, reading its binary content and exposing it as characters. By default, the characters you read are decoded using the default charset. Starting with the JDK 18 this charset is UTF-8.

```java
try (
    var is = Files.newBufferedInputStream(path);
    var reader = new InputStreamReader(is);
) {
    String s = reader.read(...);
}

try (
    var is = Files.newBufferedOutputStream(path);
    var write = new OutputStreamWriter(is);
) {
    ... = reader.read(...);
}
```

One last word, you also have an `OutputStreamWriter` class that extends `Writer`, so that it can write characters and strings on the OutputStream it is built on neat
</details>

## 199. What is a Cyclic Barrier?
<details>
  <summary>Short Answer</summary>

A class from `java.util.concurrent`
</details>
<details>
  <summary>Less Short Answer</summary>

A cyclic barrier is there to synchronize a set of thread and that can release them once they are all waiting on this barrier. You create a CyclicBarrier by giving it the number of threads that will synchronize on it, then each thread should call `barrier.await()` and blocks on this call. When the right number of calls to await has been issued, then the barrier opens, releasing all the blocked threads and because it is cyclic, the barrier will close and you can open it by calling await() again.

```java
var barrier = new CyclicBarrier(3);
Runnable task = () -> {
  try {
      // do something
  } catch (Exception e) {
      // application exceptions
  } finally {
      barrier.await();
      // barrier exceptions
  }
};
```

One last word, cyclic barriers may be interesting if you need to conduct some processings in parallel but you should prefer parallel streams if you can use them
</details>

## 200. What is the Heap Memory?
<details>
  <summary>Short Answer</summary>

The memory managed by your garbage collector.
</details>
<details>
  <summary>Less Short Answer</summary>

The memory used by the JVM is made of several parts. The Heap Memory is the one in which your objects are stored. When you call a `new ArrayList()` for instance, what you get is a reference to some piece of memory that lives in a heap memory. Then, when you do not need this ArrayList anymore, the garbage collector will detect it and will reclaim it to use it for other objects. There are several strategies implemented by different garbage collectors, depending on what you need for your application.

```java
// may be off heap
var buffer = ByteBuffer.allocateDirect(size);

// Memory api
try(var arena = Arena.ofconfined()){
    MemorySegment segment = arena.allocate(size)
}
```

One last word, there is also an off-heap memory not managed by your garbage collector. The JDK gives you two apis to access it; ByteBuffer and the Memory API but that will be for another time
</details>

## 201. How is the reduce() method working?
<details>
  <summary>Short Answer</summary>

It reduces the elements of a Stream
</details>
<details>
  <summary>Less Short Answer</summary>

There are two reduce() methods on the Stream interface; the first one takes only the reduction operation in the form of a Lambda expression. The first element and the second element of the stream are passed to this Lambda, then the result and the third element then the result and the fourth until all the elements of the Stream are consumed. The second overload takes the identity element of your reduction operation. This identity element is then used as the first element of the reduction. If your stream is empty, and you gave an identity element then this element is returned if not then the reduction is undefined reason why the reduction is an empty optional

```java
// reduce
var result = Stream.of(1, 2, 3, 4).reduce((i1, i2) -> i1 + i2);
// 1 + 2 -> 3
// 3 + 3 -> 6
// 6 + 4 -> 10

var result = Stream.of(1, 2, 3, 4).reduce(0, (i1, i2) -> i1 + i2);
// 0 + 1 -> 1
// 1 + 2 -> 3
// 3 + 3 -> 6
// 6 + 4 -> 10

var result = Stream.<Integer>of(1, 2, 3, 4).reduce(0, (i1, i2) -> i1 + i2);
// 0

Optional<Integer> result = Stream.<Integer>of(1, 2, 3, 4).reduce((i1, i2) -> i1 + i2);
// Optiional.empty
```

One last word, that's why you need optionals in Java to have correct reductions
</details>

## 202. What are the Primitive types in Java?
<details>
  <summary>Short Answer</summary>

They are 7 of them
</details>
<details>
  <summary>Less Short Answer</summary>

There are 4 integer types `byte`, `short`, `int`, `long` then 2 for floating-point numbers; `float` and `double` and `char` for characters. Primitive types are values, so they are not references. A primitive type can never be null. There are all associated with a wrapper type, which is a class with the same name. You can check these classes for very useful methods on them like parsing, valueOf() and compare()

```java
// integer types
// bytes    8 bits
// short    16 bits
// int      32 bits
// float    64 bits

// floating-point types
// float    32 bits
// double   64 bits

// character
// char     16 bits

// Parsing
var d = Double.parseDouble("3.14");
var i = Integer.parseInt("314");
// Comparing
int order = Float.compare(f1, f2);
```

One last word, operating on primitive types is super fast. No indirection, no pointer chasing. This is what you need to get the best performance, and this is what the Valhalla project aims to bring for object types, but that will be for another time.
</details>

## 203. What is an Optional?
<details>
  <summary>Short Answer</summary>

A wrapper type that can be empty
</details>
<details>
  <summary>Less Short Answer</summary>

Optionals are there to correctly handle reduction in the case of empty streams. In that case, you need to return the identity element of your reduction operation. You need that because if you combine this result with the reduction of another non-empty stream, you still need the correct result. The problem is that many reductions do not have an identity element that, the case for `max()`, `min()` or `average()`. Returning an empty optional is a way to solve this issue

```java
var stream1 = IntStream.of(-1, -2, -3);
var stream2 = IntStream.of();
var max1 = stream1.max();
var max2 = stream2.max(); // 0?
var max = max(max1, max2); // 0???
```

One last word, even if you never stream empty collections, you may still have to deal with filter operations or parallel streams and both can produce empty streams without you realizing it
</details>

## 204. What is an Expression?
<details>
  <summary>Short Answer</summary>

Something that produces a value.
</details>
<details>
  <summary>Less Short Answer</summary>

An expression is a combination of any operands, operators or method calls that in the end produces a single value. There are language constructs in Java that are not expressions that the case for the `if-else` or the `while` statements. The `switch` used to be a statement, but is now also an expression as for the JDK14 and it is suddenly much more useful. You can switch on Integer types(not longs), enumerations, strings and types

```java
var i = 0;
var j = i++;
var s = "Hello";
var l = s.length();

while(i++ < 10) {
    ...
}

var day = ...;
switch(day) {
    case SATURDAY:
    case SUNDAY:
        println("Week-end");
}

var result = switch(day) {
case SATURDAY, SUNDAY -> "Week-end";
default -> "Week-end";
};
```

One last word, creating switch expressions on seal types is part of the Data Oriented Programming Paradigm, currently being implemented in Java, super interesting but that will be for another time
</details>

## 205. What is the ByteBuffer?
<details>
  <summary>Short Answer</summary>

A class from `java.nio`
</details>
<details>
  <summary>Less Short Answer</summary>

`NIO` stands for New Input/Output that was new in 2002 so it's now called Non-Blocking IO. A ByteBuffer can be used to allocate elements on the off-heap memory and to map files in memory. They suffer from several caveats. First, they are indexed with ints. And second, they can't be closed explicitly, meaning that you cannot deallocate the off-heap memory: This class is now superseded by the `MemorySegment` class indexed with Longs. MemorySegment are created by Arenas that you can close to deallocate them

```java
var byteBuffer = ByteBuffer.allocateDirect(10);
var segment = Arena.ofConfined().allocate(10); // Long

try(var arena = Arena.ofConfined()) {
    var segment = arena.allocate(1_024L);
    ...
} // close() deallocate segment
```

One last word, MemorySegments and Arenas are part of the JEP-454 but that will be for another time
</details>

## 206. What is a non-denotable type?
<details>
  <summary>Short Answer</summary>

A type inferred by the compiler
</details>
<details>
  <summary>Less Short Answer</summary>

A non-denotable type is created by the compiler in several places. One of them is when you create an anonymous class. They are also used for intersection types, you can check the JEP-286 for more details and examples. You can use the inferred type of an anonymous class with the `var` keyword. In that case, you have access to the fields and methods of the anonymous type. You can use this feature to create mutable boxes for instance, which will be much more efficient than using an atomic variable

```java
var counter = new Object() {
    int count = 0;
};
counter.count++;
println("count = " + count);
```

```java
var countingCollector = Collector.of(
    () -> new Object() {int count = 0;},
    (box, element) -> box.count++;
    (box1, element1) ->{
        box1.count += box2.count;
        return box1;
    },
    box -> box.count;
);

var count = Stream.of(0, 1, 2, 3).collect(countingCollector);
println("count = " + count);
// > count = 4
```

One last word, atomic variables are costly performance wise, and they are there to handle concurrency. You should not use them outside of this context
</details>

## 207. What is the difference between a Zip and a Gzip stream?
<details>
  <summary>Short Answer</summary>

Gzip can compress a single file, Zip can compress a full directory tree
</details>
<details>
  <summary>Less Short Answer</summary>

Both are built on the same compression algorithm called `deflate`. Both are modeled by their own input and output stream classes, but zip is a little hairy to use. You first need to create zip entries for directories and files, then right after adding a file entry you need to add the content of that file. Reading this content mirrors this procedure. You first need to discover the entries, then read the files.

```java
var path = Path.of(...);
try(
    var os = Files.newOutputStream(path);
    var zos = new ZipOutputStream(path);
    var printer = new PrintWriter(path);
){
    zos.putNextEntry(new ZipEntry("dir1/"));
    zos.putNextEntry(new ZipEntry("dir2/file.txt"));
    printer.println("Hello!");
}
```

One last word, you can actually create a file system for that, and then you can just create directories and copy files to this file system, normally much simpler.
</details>

## 208. What is a Sequenced Map?
<details>
  <summary>Short Answer</summary>

An interface
</details>
<details>
  <summary>Less Short Answer</summary>

It is a nice addition to the Collections Framework in a `JDK 21`. It models Map that have a defined encounter order. Because this order exists, you can get the first entry or the first key or the last entry or last key. SequenceMap gives you other methods like `reversed()` that gives you a reversed view on the map. No copy is made. Implementation wise: TreeMap and LinkedHashedMap are both SequencedMap.

```java
// getting the first element
var firstEntry = map.firstEntry();
var firstKey = map.sequencedKeySet().first();

// getting the last element
var lastEntry = map.lastEntry();
var lastKey = map.sequencedKeySet().last();

// reversed
var reversedEntries = map.reversed();
var reversedKey = map.sequencedKeySet().reversed();

// implementations
TreeMap<K, V>
LinkedHashedMap<K, V>
```

One last word, Sequence Collection and SequenceSet have also been added along with the SequencedMap interface. That's the `JEP-431` that you can check for all the details, design decisions and examples.
</details>

## 209. What is the Void type?
<details>
  <summary>Short Answer</summary>

A class
</details>
<details>
  <summary>Less Short Answer</summary>

This class is used in a Reflection API. The Reflection API gives you access to the return type of method that can be void. Because the `getReturnType()` returns a Class, this Void type was added to model this type. You could call that a dirty hack. That being said, you cannot create an instance of this type, and you cannot get anything of this type so apart from this use in the Reflection API and also in the MethodHandle API by the way, there is not much you can do with it.

```java
Class<Void> returnType = List.class
    .getMethod("clear")
    .getReturnType();

void process(Object o) {
    if (o instanceof Void v) {
        // always false!
    }
}
```

One last word, the compiler lets you use void in an instanceof or in a switch on types, but that's pretty useless because the result will always be false so don't do it.
</details>

## 210. Why are Vector and HashTable not deprecated?
<details>
  <summary>Short Answer</summary>

There's no short answer to this one.
</details>
<details>
  <summary>Less Short Answer</summary>

These classes are there to stay for backward compatibility reasons. Removing them would break some old code. Deprecating something creates a warnings at compile time telling you, "Hey, this isn't unsafe to use. It will be removed in the future". That's not the case for `Vector`s and `HashTable`s. These classes are old but certainly not unsafe. Using them is not great but not harmful. Removing them could be harmful

```java
// don't use
Vector<E>
Stack<E>
HashTable<K, V>
// use (concurrent)
CopyOnWriteArrayList<E>
Collections.synchronizedList(list)
Vector<E> // yes
ArrayBlockingQueue<E>
ConcurrentHashMap<K, V>
// Collection, not a list
ConcurrentLinkedQueue<K, V>

// use
ArrayList<E>
ArrayDeque<E>
HashMap<K, V>
```

One last word, maybe in a future there will be a way to advertise that there is a better pattern than these, in your IDE for instance, without generating compiler warnings. That would be great
</details>

## 211. What does late binding mean?
<details>
  <summary>Short Answer</summary>

It has to do with knowing what method should be called at runtime.
</details>
<details>
  <summary>Less Short Answer</summary>

When you call an interface method in your code or any method that can be overridden, the compiler cannot tell which method would be called at runtime since it depends on the concrete type you have. Thus the name: late binding, which means that your method call is bound to an implementation only at runtime. Early binding means that this binding can be resolved at compile time. That's the case when you call a particular overload of a method.

```java
int size(List<String> strings) {
    // strings is a list
    return strings.size();
}

// binds to ArrayList.size()
var s1 = size(new ArrayList<>());

// binds to LinkedList.size()
var s1 = size(new LinkedList<>());
```

One last word, late binding occurs when you call a method that can be overridden. It has a cost but can be optimized in some cases.
</details>

## 212. How is Stream.distinct() working?
<details>
  <summary>Short Answer</summary>

It removes the duplicates from the stream.
</details>
<details>
  <summary>Less Short Answer</summary>

Internally distinct adds the elements of the stream in a `HashSet`. When you add an element to a HashSet, the `add()` method returns the boolean. If this boolean is false it means that the element was not added because it was already in HashSet and in that case distinct() does not push this element to the downstream. If it is true this element is immediately pushed to the downstream because it was not in a HashSet so internally, distinct() bufferizes all the different elements of your stream.

```java
var map = new HashMap<String, Integer>();
map.put("one", 1);
map.put("two", 2);
map.put("four", 3);

// UNORDERED stream
var distinct = map.value().stream().distinct().toList();
// > [3, 1, 2]

var ints = List.of(1, 2, 1, 3, 3, 2);

// ORDERED stream
var distinct = ints.stream().distinct().toList();
// > [1, 2, 3]
```

One last word, if you call distinct() on an `ORDERED` stream then a `LinkedHashSet` is used instead of a regular HashSet to preserve the order of your stream precisely.
</details>

## 213. What does capturing a variable mean?
<details>
  <summary>Short Answer</summary>

Capturing is used when a Lambda refers to a field or a local variable.
</details>
<details>
  <summary>Less Short Answer</summary>

A Lambda expression can refers to the fields of a class it is declared in and to the local variables of the method it is declared in. In case your local variable is not declared `final`, the compiler will try to make it final for you and if it can, the viable becomes effectively final and you can capture it. If it can't, then you get the compiler error.

```java
class Box {
    // non-final
    int value;

    Supplier<Integer> box() {
        return () -> value;
    }
    
    Supplier<Integer> box() {
        int value = 3;
        // value becomes effectively final
        return () -> value;
    }
    
    Supplier<Integer> box3() {
        int value = 3;
        value++;
        // value can not be effectively final
        // -> COMPILER ERROR
        return () -> value;
    }
}
```

One last word, returning a capturing lambda can expose the captured state to race conditions. Local variables are never subject to race conditions in Java, reason why you can't capture them if they are not final.
</details>

## 214. How can you create temporary files?
<details>
  <summary>Short Answer</summary>

There is a flag for that
</details>
<details>
  <summary>Less Short Answer</summary>

The factory methods from the `Files` factory class can take `Standard Open Options` as parameters. One of them is called, `DELETE_ON_CLOSE`. If you pass it, the JVM will try to delete the corresponding file when you close this writer or this OutputStream, if you don't close it and it's a mistake, you should close it then it will try to delete it when you exit your application.

```java
var path = Path.of(...);
try(
    var writer = Files.newBufferedWriter(path, StandardOpenOption.DELETE_ON_CLOSE)
){

} // tries to delete path on close()
```

One last word, you should use this option with caution as you can't be sure that some other outside process opened your file, so deleting it may be either impossible or dangerous or both
</details>

## 215. What is Collection.retainAll() working?
<details>
  <summary>Short Answer</summary>

It computes the intersection of 2 Collections.
</details>
<details>
  <summary>Less Short Answer</summary>

`retainAll()` only keeps the element of this Collection that are also in the Collection you pass as an argument. So to be kept, an element needs to be present in both Collections. `retainAll()` returns a boolean that is true if this collection was modified. So you can only call this method on Collections that are modifiable. `retainAll()` calls `contains()` on the Collection you pass for each element of this Collection. So if you want this call to be efficient, you should pass HashSet to retain all.

```java
var ints = new ArrayList<>(List.of(1, 2, 3, 4));
var others = List.of(3, 4, 5, 6);
ints.retainAll(others);
// > [3, 4]

// Set Operations
addAll(other); // Union
removeAll(other); // Complement
retainAll(other); // Intersaction
```

One last word, there are 3 methods to deal with sets in the Collection Framework, `addAll()` for the union, `removeAll()` for the complement and `retainAll()` for the intersection
</details>

## 216. What does tearing mean?
<details>
  <summary>Short Answer</summary>

It has to do with concurrency and 32 bits vs 64 bits machines.
</details>
<details>
  <summary>Less Short Answer</summary>

As you know, some types are stored on 64 bits. On a 64 bits machine, writing a long or a double in memory is done in one operation but on the 32bits machine, you need 2 write operations to write a full long. If you're not cautious in a multi-thread environment, the thread during the write operations can be interrupted. It means that some other thread could see an intermediate state where only the 32 first bits have been updated but not the last. This is what tearing is.

```java
// 1 write op
var i = 0xFFFE;

// 1 write op on 64 bits
// 2 write ops on 32 bits
var l = 0xFFFE_FFFE;
l += 0x0001_0001;

// on 32 bits; you could read 0xFFFF_FFFE or 0xFFFE_FFFF 
```

One last word; you can prevent that using `synchronization`, but it has a cost.
</details>

## 217. What is a stream builder?
<details>
  <summary>Short Answer</summary>

A builder for streams.
</details>
<details>
  <summary>Less Short Answer</summary>

You can build stream by using a `Stream.Builder` builder. The pattern is the following; first, you need to create this builder with the `builder()` factory method and second, you can add object to it with the `add()` calls that you can chain or call `accept()`. Once you're done adding elements, you can call `build()` to create your stream, and you can only call build once, and then you can use this stream normally. Note that this stream is ordered and can accept any value, including null values.

```java
var builder = Stream.builder();
builder
    .add(1)
    .add(2)
    .add(3);

builder.accept(4);
builder.accept(5);
// only once
var stream = builder.build();
```

One last word, this is useful when you can only generate your objects one by one. You do not need to put them in an array or collection. You can rely on the internal `SpinedBuffer` of this builder. Neat.
</details>

## 218. How can you stream the content of a text file?
<details>
  <summary>Short Answer</summary>

There are methods for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are 2 patterns to do that depending on what you have. If what you have is a `Path`, then you can call the `lines()` method of the Files factory class and pass this path as an argument, and if what you have is a `BufferReader`, then you can call `lines()` directly on it. Note that, this lines method does not exist on regular Readers. What you get is a Stream of the lines of your text file. The nice thing is that the Stream interface is itself `AutoClosable`, so you can create this stream in a try with resources statement. It will close this stream, then in turn calls the `close()` method of the underlying Reader.

```java
var path = ...;
try(var lines = Files.lines(path)){
    // do something with lines
}// close the stream and the file

try(
    BufferedReader reader = ...;
    var lines = reader.lines(path);
){
    // do something with lines
}// close the stream and the file
```

One last word, you also have a `lines()` method on the String class that does the same thing. Neat.
</details>

## 219. What is a ReadWriteLock?
<details>
  <summary>Short Answer</summary>

An interface.
</details>
<details>
  <summary>Less Short Answer</summary>

This has to do with concurrent programming. Read-write lock is useful in situations where you want to allow concurrent reads, but you need to have exclusive write operations. It works better when you have many reads and very few writes. The pattern is the following; you create an instance with the Reentrant Read-Write Lock implementation, then acquire the read or the write lock, use it, and release it in a finally block. Releasing it in a finally block is important because it will be executed even if you have an exception at runtime.

```java
var lock = new ReentrantReadWriteLock();

// Read
var readLock = lock.readLock();
readLock.lock();
try {
    // all read allowed
    // no write
} finally {
    readLock.unlock();
}
```

One last word, you can impose fairness on this implementation, giving the priority to the longest waiting thread, but it has a cost.
</details>

## 220. How is Collection.removeIf() working?
<details>
  <summary>Short Answer</summary>

It removes the elements of a collection using the Predicate passed as an argument.
</details>
<details>
  <summary>Less Short Answer</summary>

The implementation of `removeIf()` varies depending on the collection you have. The default behavior is implemented in the collection interface. It iterates over the elements of the Collection, and remove them if they match the Predicate. This is how it works for `HashSet` or `LinkedList` for instance. Then this method is overridden in `ArrayList`. ArrayList scans and marks all the elements to be removed, then removes them in a second pass.

```java
var ints = new ArrayList<>(List.of(1, 2, 3, 4, 5));
ints.removeIf(e -> e % 2 == 0);
// > [1, 3, 5]

var ints = List.of(2, 2, 2, 2, 2);
// Don't do that!
var list = new ArrayList<>(ints);
list.removeIf(e -> e < list.size());
// > []
```

One last word; be careful your Predicate should not read the collection it works on or throw any exception, because then the behavior could be different on the ArrayList and on other implementations.
</details>

## 221. What is a WeakReference?
<details>
  <summary>Short Answer</summary>

A reference that is managed by the Garbage Collector in a certain way.
</details>
<details>
  <summary>Less Short Answer</summary>

You can create an instance of Weak Reference by passing a reference to any object. What you're doing is actually telling the Garbage Collector, "Hey, if you need some space, you can reclaim this object". If some other object has a regular reference to your object, then calling `get()` will always return your object. But if at some point no regular reference exist anymore, then the Garbage Collector is allowed to set the object your weak reference is pointing to, to null and reclaim this object, calling `get()` will then return null.

```java
var weakRef = new WeakReference<>(user);
var user = weakRef.get();
weakRef.clear();

var noMoreUser = weakRef.get();
// > null
```

One last word; WeakReferences are used in WeakHashMap a map that can be really useful to design caches, but that will be for another time.
</details>

## 222. What is an IdentityHashMap?
<details>
  <summary>Short Answer</summary>

A map.
</details>
<details>
  <summary>Less Short Answer</summary>

When you look for a key in a map, whether it is because you need to put a new key value up here in it or because you are looking for a key, your first compute hash code for that key, and because two keys that are different can still have the same hash code, you compare them. In a regular HashMap, you compare them using their `equals()` method. In an `IdentityHashMap` you use `==`, that is reference equality so if you run this code you will end up with one key-value pair in your map and if you run this one you end up with two

```java
var map = new HashMap<String, String>();
map.put(new String("one"), "one");
map.put(new String("one"), "one");
println("size: " + map.size());
// > size: 1

var map = new IdentityHashMap<String, String>();
map.put(new String("one"), "one");
map.put(new String("one"), "one");
println("size: " + map.size());
// > size: 2
```

One last word; IdentityHashMap can work as long as your keys can be referenced so don't use value objects in them because it will fail when Valhalla is there.
</details>

## 223. How can you limit a Stream?
<details>
  <summary>Short Answer</summary>

There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Technically speaking, you are not really limiting a stream. What you are saying is that once that stream processed the given amount of object, it should stop and you need to be careful because at each stage, what you get is a new Stream object. If what you need is to skip the first two elements and the last two elements, then if you write the following code what you get is not what you expect because you forgot that the stream on which you call limit consumes only four elements not six so the correct code is this one.

```java
var ints = Stream
        .of(1, 2, 3, 4, 5, 6)
        .skip(2)
        .limit(4)
        .toList();
// > [3, 4, 5, 6]

var ints = Stream
        .of(1, 2, 3, 4, 5, 6)
        .skip(2)
        .limit(2)
        .toList();
// > [3, 4]

```

One last word; `skip()` and `limit()` only make sense on ORDERED streams and both manage an internal mutable counter so don't use them in parallel streams
</details>

## 224. What is a Latch?
<details>
  <summary>Short Answer</summary>

A closed door that will open after you knocked a certain amount of times.
</details>
<details>
  <summary>Less Short Answer</summary>

A `CountDownLatch` is a class used in congruent programming. You create an instance of it by giving it a counter, some threads will call `latch.await()` and some other threads can also call the `latch.countdown()` method, which will decrease the internal counter. Once this counter reaches 0, then the door opens and all the threads blocked on the `await()` calls are free to run. Once a latch opens, it cannot be closed again so you can use a latch for instance to start an application where you need to initialize resources concurrently.

```java
var latch = new CountDownLatch(2);
var t1 = Thread.ofPlatform();
var t2 = Thread.ofPlatform();
var t3 = Thread.ofPlatform();
// in t1
latch.await(); // blocks
// in t2
latch.countdown();
// in t3
latch.countdown();
// -> Latch.await is unblocked
```

One last word; you can check the `CyclicBarrier` class, if what you need is something that you can close again.
</details>

## 225. What is a try with resources statement?
<details>
  <summary>Short Answer</summary>

A great language feature that can close your resources for you.
</details>
<details>
  <summary>Less Short Answer</summary>

The try with resources statement works with any class that implements `AutoClosable` that defines only one method `close()` so you can use it with all your classes that have a `close()` method that returns void. You create your instances as the argument of the `try()` and then when your program exits the following block of code, whether it is with an exception or not all the close() methods are called in the right order

```java
interface MyResource implements AutoClosable {
    void close() {
        // close this resource
    }
}

try(
    var reader = // create a reader
    var resource = new MyResource(reader);
) {
    //var resource = new MyResource(reader); // don't do that
    // play with resource
} catch (Exception e) {
    // Log e
}// calls resource.close() then calls reader.close()
```

One last word; it's important to open all your resources within the `try()` because if you don't, you may have some buffer that will not be properly flushed before the close() is called leading to some loss of data.
</details>

## 226. What is a Gatherer?
<details>
  <summary>Short Answer</summary>

An interface.
</details>
<details>
  <summary>Less Short Answer</summary>

You can see a Gatherer as the equivalent of a `Collector`, but for intermediate operations. The Gatherer API gives you 3 elements; The Gatherer interface, a `gather()` method on the stream interface, and a Gatherers factory class with some ready-to-use gatherers. A Gatherer can model intermediate operations that do not exist on the Stream API. Suppose that you want to remove the duplicates from a Stream of Strings of characters, but ignoring case differences. You can't do it with the stream API, but you can design a gatherer to do that.

```java
// interface
interface Gatherer<T, A, R> {}

// method
interface <R> Stream<R> gather(Gatherer<? super T, ?, R> g){}

// Factory class
class Gatherers{}

var strings = Stream.of("one", "One", "ONE").distinct().toList();
// > ["one", "One", "ONE"]

var strings = Stream.of("one", "One", "ONE").gather(removeDupIngCase).toList();
// > [one]
```

One last word; gatherers can do many things. They can push as many elements as you need to the DownStream, they can manage an internal mutable state, and they can decide to interrupt the Stream or not. Neat.
</details>

## 227. What is type inference?
<details>
  <summary>Short Answer</summary>

A way to deduce the type of a variable or an argument.
</details>
<details>
  <summary>Less Short Answer</summary>

There are many places where you do not declare the type of the variable you use and where the compiler needs to make sure that this type is correct. For instance, when you pass a lambda method, the compiler checks if this lambda matches the type of the parameter this method declares. In the `JDK10` a `var` keyword was added to the language to extend the scope of type inference.

```java
var sum = IntStream.of(1, 2, 3, 4)
        // IntUnaryOperator
        .map(i -> i * 2)
        // IntPredicate
        .filter(i -> i > 3)
        // sum is of type int
        .sum();

// DOES NOT COMPILE
// it must have an initializer
var someVariable;
var someOtherVariable = null;
```

One last word; this `var` keyword can be used only for local variables, not fields nor method parameters, and these variables needs to have an initializer.
</details>

## 228. What is putIfAbsent()?
<details>
  <summary>Short Answer</summary>

A method from the `MAP` interface.
</details>
<details>
  <summary>Less Short Answer</summary>

`putIfAbsent()` takes a key and a value and binds this value to this key under a condition that may be slightly different from what you expect. If you check the source code of `putIfAbsent()` you can see that it does not call `contains()` but `get()` and does the binding `get()` returns null, meaning that if the key is bound to null in your Map, (why would you do that???) then it remaps it with the new value. Some map implementations do not accept null values or keys which is a good idea.

```java
public interface Map<K, V> {
    default V putIfAbsent(K key, V value) {
        V v = get(key);
        if (v == null) {
            v = put(key, value);
        }
        return v;
    }
}
```

One last word; `putIfAbsent()` returns the value that was previously bound to this key, which may be null. So be careful with that.
</details>

## 229. What is a PrintWriter?
<details>
  <summary>Short Answer</summary>

A writer.
</details>
<details>
  <summary>Less Short Answer</summary>

This type is important because it's the type of `System.out` on which you call `println()` to pass "Hello World" to it. It is an extension of the Writer class and it's the class that carries the `printf()` and `println()` methods that takes this nifty, horrible format as a parameter. This format is coming from C and it allows you to format your strings of character to properly display them on text terminals. Yes that was some time ago. By the way, this format is documented in the java.util.Formatter class in case you need it.

```java
class PrintWriter extends Writer {
    PrintWriter printf(...){}
    void println(...){}
}

package java.util;
final class Formatter {}

// Extensions;
// ChoiceFormat
// CompactNumberFormat
// DateFormat
// DecimalFormat
// ListFormat
// MessageFormat
// NumberFormat
// SimpleDateFormat
```

One last word; there are several formatting classes in the JDK. Another one is based on the Format abstract class extended by MessageFormat or SimpleDateFormat. But that will be for another time
</details>

## 230. What is a ThreadLocal variable?
<details>
  <summary>Short Answer</summary>

An old stuff from Java 2.
</details>
<details>
  <summary>Less Short Answer</summary>

ThreadLocal variables were added to allow the passing of arguments from a servlet to another servlet without having to rely on method parameters. That was very useful in the early days of J2EE because a servlet was actually a callback. Now some of the design decisions made at that time do not fit very well with modern frameworks and especially with Virtual Threads. Reason why the Loom project that delivered Virtual Threads in the JDK 21 is developing `ScopedValues`. ScopedValues does the same thing as ThreadLocals but without the drawbacks.

```java
var v = new ThreadLocal<String>();
v.set("Hello Duke");

var duke = v.get();
// DONT FORGET
v.remove();
```

One last word; ThreadLocal variables can be the source of security vulnerabilities in your application, so do not forget to call remove() on them once you're done with them.
</details>

## 231. What is a final field?
<details>
  <summary>Short Answer</summary>

A field with the final modifier on this declaration.
</details>
<details>
  <summary>Less Short Answer</summary>

A final field can be static or not and if it is a static field then it must have an initializer and once it has been initialized, it cannot be modified anymore. For instance, `Mmath.Pi` is a public static final field defined in the Math class. If your field is an instance field, then it needs to be initialized before your object is fully constructed. And once you give a value to it, you cannot change it even from within a constructor.

```java
class Math {
    public static final double PI = 3.141592653589793;
}
class User {
    // useless
    volatile final String name;
    User(String name) {
        this.name = name;
    }
}
```
One last word; final also means that the value of your fields are visible from other threads so you never need to declare a final field volatile, for instance. Neat.
</details>

## 232. How can you sort a Collection?
<details>
  <summary>Short Answer</summary>

well, you can't.
</details>
<details>
  <summary>Less Short Answer</summary>

It does not make sense to sort the Collection because the Collection doesn't have any order. The elements you will see if you iterate over them could change from one iteration to the other. You may be thinking that sorting only makes sense for List, since list are ordered and indeed there is a `sort()` method on the List interface, but you can also sort some sets that are actually `SortedSet` or `NavigableSet`. And this is captured by `Sequenced Collection` added in the JDK 21. `SequencedSet` is an extension of Sequence Collection, and there is also a `SequenceMap` for maps.

```java
interface List<E> {
    void sort(Comparator<E> cmp) {}
}
interface SequencedCollection<E> {
}
interface SequencedSet<E> extends SequencedCollection<E> {
}
```

One last word; ordering and sorting are two different notions. You need ordering to sort, but you can order without sorting.
</details>

## 233. How can you create an Iterable from a Stream?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The idea is to avoid putting all the elements produced by the stream in a Collection or an Array to save on memory. So what you can do is get the Spliterator of the stream and use a factory method of the Spliterator class. An itable is basically a Supplier, so you can pass the construction of this iterator to build your Iterable. This Iterable produces elements as they are pulled by the underlying Stream without buffering them.

```java
var stream = ...;
// NO!
Iterable iterable = () -> stream.toList().iterator();
Iterable iterable = () -> Spliterator.iterator(stream.spliterator());


```

One last word; be careful because a Stream can produce an unbound number of elements so you probably need to protect your application against that.
</details>

## 234. What is a VarHandle?
<details>
  <summary>Short Answer</summary>

An object to access fields.
</details>
<details>
  <summary>Less Short Answer</summary>

You may be thinking that `VarHandle` is the equivalent of MethodHandle, but to access fields. It's actually not the case. You can access fields with MethodHandle and VarHandle was added in the JDK 9, where method handle was added in the JDK 7 so during these 6 years, MethodHandle was used to access fields. What VarHandle gives you is access to fields but with a concurrent semantic like `volatile` or `atomic`. Accessing a field using this mode mimics the fact that the field was defined as a volatile field, for instance.

```java
record User(String name) {}
var user = new User("maria");
var lookup = MethodHandles.lookup();
var varHandle = lookup.findVarHandle(User.class, "name", String.class);
varHandle.accessModeType(AccessMode.GET_VOLATILE);
String name = (String) varHandle.get(user);
// > name = maria
```

One last word; be careful because accessing a field value using a VarHandle ignores the possible volatile declaration on that field.
</details>

## 235. What is a MessageFormat?
<details>
  <summary>Short Answer</summary>

A class.
</details>
<details>
  <summary>Less Short Answer</summary>

MessageFormat works with a pattern and this pattern can be used to format messages from arrays of object or to parse strings of characters to extract the information it contains. There is one major trap in the MessageFormat class. You may be tempted to reuse your MessageFormat and cache them in public static variables for instance. Well, don't do that. A MessageFormat is a mutable object and it's not thread safe so sharing such an instance between threads will produce race-conditions.

```java
var format = new MessageFormat("In {0} Java will turn {1,number}");
var result = format.format(new Object[]{"2025", 30});
// > In 2025 Java will turn 30
```

One last word; date formatting has been superseded by the Date and Time API in the JDK 8, so you may want to check the `DateTimeFormatter` class that will be for another time.
</details>

## 236. What is a Collector built on?
<details>
  <summary>Short Answer</summary>

3 elements plus 1.
</details>
<details>
  <summary>Less Short Answer</summary>

A Collector collects the elements of the Stream in a mutable container. For that, it needs 2 elements; one used to build a mutable container in the form of a Supplier and another one to add an element to this container in the form of a BiConsumer and that's the Accumulator. Then, you can use a Collector in parallel, meaning that several instances of the container may be built in different threads. At some point, you will need to combine them that's the Combiner, which is a BinaryOperator and the last one is made to make your Container non-modifiable, for instance. That's the Finisher and it's a Function.

```java
var collector = Collector.of(
    () -> new ArrayList<>(),
    (list, e) -> list.add(e),
    (list1, list2) -> {
        list1.addAll(list2);
        return list1;
    },
    list -> Collections.unmodifiableList(list)
);
```

One last word; a collector also has Characteristics but that will be for another time.
</details>

## 237. What does escape analysis mean?
<details>
  <summary>Short Answer</summary>

It means performance!
</details>
<details>
  <summary>Less Short Answer</summary>

There are cases in your code where you declare variables that are objects. You already know that they will be destroyed very soon. Objects are a little costly to create and then they need to be garbaged. And sometimes they are just not referenced in your code like the iterator in the for-each pattern or they do not escape the method you're in. In these cases, the JVM may decide not to create these objects. It uses their content where it's needed, but it does not create them.

```java
var ints = List.of(1, 2, 3);

// compiles with an iterator
for (var i: ints){
    // do something with i
}
// that is not in the code!
// What about not creating it at runtime?
```

One last word; on the stack it's called `scalarization`. and on the Heap `flattening`. Something `Valhalla` already does very well .
</details>

## 238. What is getOrDefault()?
<details>
  <summary>Short Answer</summary>

A method from the Map interface.
</details>
<details>
  <summary>Less Short Answer</summary>

`getOrDefault()` takes 2 parameters, a key and a default value. You may be thinking that if the key is not in the Map then it returns the default value. `getOrDefault()` does not check if the key is in the Map with `contains()`, it checks if the `get(key)` returns null. If you have a Map that does not accept null values like `ConcurrentHashMap`, then yes `getOrDefault()` returns the default value you provide if the key is not in the Map. But if your Map accepts null values and that the case for `HashMap` then it also returns the default value in case of a null value.

```java
interface Map<K, V> {
    default V getOrDefault(K key, V value) {
        if (get(key) == null) {
            return value;
        } else {
            return get(key);
        }
    }
}
```

One last word; `getOrDefault()` is aligned with what `putIfAbsent()` does we already talked about that.
</details>

## 239. What is this?
<details>
  <summary>Short Answer</summary>

come on...
</details>
<details>
  <summary>Less Short Answer</summary>

`This` is a keyword of the language that is a reference on the object you are in. Because it is a reference on your instance, you cannot use it in static members of your class for obvious reasons. One fun fact: you can write your methods in that way with `this` as a first parameter. This is actually the trick the compiler is using to give you a this reference in your method. And that's a very good way to write unreadable code and to trick people.

```java
class User {
    String name;
    String getName(User this) {
        return this.name;
    }
    @Override
    String toString(User this) {
        return "User" + this.name;
    }
}
```

One last word; this is also a way to call another constructor from the constructor you are in. There used to be restrictions on the calling of constructors within constructors, which have been lifted for `Valhalla` to have immutable objects, but that will be for another time.
</details>

## 240. How expensive is a Thread?
<details>
  <summary>Short Answer</summary>

A thread is quite expensive.
</details>
<details>
  <summary>Less Short Answer</summary>

It actually depends on your operating system because an instance of a Thread class is a wrapper on a thread provided by your OS. A kernel thread holds several megabytes of memory and may take several milliseconds to create, so yes it is an expensive resource. Reason why application create them when they start and try to keep them alive and reuse them. This leads to the callback-based asynchronous programming model that can work with very few threads.

One last word; all this is valid for kernel threads. Virtual threads on the other hand are like regular objects. You can create them on demand and have as many as you need in your application, but that will be for another time.
</details>

## 241. What is Pattern Matching?
<details>
  <summary>Short Answer</summary>

An old feature from the 70s that is making it to the Java language.
</details>
<details>
  <summary>Less Short Answer</summary>

Pattern Matching was defined by the functional programming people about 50 years ago. So far, there are 2 patterns in Java, `Type Pattern` and `Record Pattern`. When you write `o instanceof string s` what you're really asking is: could this variable o be declared as String s?. And if it is the case, then s, called the pattern variable, is created and you can use it where it makes sense. With Record Pattern you can deconstruct records and create pattern variables for their components.

```java
record Pattern(int x, int y) {}
void someMethod(Object o) {
    if (o instanceof String s) {
        // you can use s here
    }
    if (o instanceof Point p) {
        // you can use p
    }
    if (o instanceof Point(int i1, int i2)) {
        // you can use i1 and i2 here
    }
}
```

One last word; there are more patterns to come, Primitive Type Patterns and Named Patterns but that would be for another time.
</details>

## 242. Why can't you map, filter, reduce a Collection?
<details>
  <summary>Short Answer</summary>

Because you don't want to map, filter, reduce a Collection.
</details>
<details>
  <summary>Less Short Answer</summary>

There are cases where the reduce operation does not need to process all the elements you have to produce a result. If you're looking for the first element, having to map and then filter all the rest of your elements would be a terrible overhead. So mapping everything, then filtering everything before reducing would be a terrible way to implement this algorithm. What you want to do is to take every element through your entire processing pipeline, one step at a time. This is what streams are doing.

```java
var objects = List.of(...);
var mapped = objects.map(...);
var filtered = mapped.map(...);
var result = filtered.findFirst();
// mapped and filtered are not needed!
```
One last word; Eclipse Collections implemented the concept of `Lazy Collections` so if this is what you need please use it.

</details>

## 243. Can you explain the parameterized types of a Collector?
<details>
  <summary>Short Answer</summary>

There are 3 of them.
</details>
<details>
  <summary>Less Short Answer</summary>

But you only need to understand the first one and the last one. The first one is the type of elements this collector can consume. The third type is the type of the element that this Collector can produce. You can leave the second type anonymous, it actually represents the internal container your Collector implementation may use.

```java
Collector<T, A, R> collector;

T: the typed consumed
R: the typed produced

Collector<E, ?, List<E>> toList = Collector.toList();
Collector<E, ?, Map<K, List<E>>> groupingBy = Collector.groupingBy(Function<E, K> mapper);
```

```java
var strings = List.of("one", "two", "three");
var joining = (Collector<CharSequence, StringJoiner, String>) Collectors.joining(", ");
var container = joining.supplier().get();
var accumulator = joining.accumulator();
var finisher = joining.finisher();

strings.forEach(s -> accumulator.accept(container, s));
var result = finisher.apply(container);
// > one, two, three
```

One last word; actually, Collectors do not depend on the stream API. You can use their Supplier, Accumulator and Finisher independently, but that will be for another time.
</details>

## 244. What does volatile mean?
<details>
  <summary>Short Answer</summary>

It has to do with the visibility of fields in a concurrent environment.
</details>
<details>
  <summary>Less Short Answer</summary>

Volatile is a keyword you can put on fields. It means that the read and write operations on this field are volatile reads and volatile writes. And this has to do with the existence of happens-before links between your read operation and your write operations. The Java Specification says that the happens-before link exists between synchronized or volatile reads and synchronized or volatile writes.

```java
class Box {
    volatile int counter = 0;
}
var box = new Box();
Thread.ofVirtual()
      .start(() -> 
        // visible
        box.counter = 1);
Thread.ofVirtual()
      .start(() -> 
        // visible
        println(box.counter));
```

One last word; a volatile reference on a mutable container does not protect the content of this container against race conditions, so be careful with that.
</details>

## 245. How can you compute the median value of an array?
<details>
  <summary>Short Answer</summary>

By using the right algorithm.
</details>
<details>
  <summary>Less Short Answer</summary>

The lazy way of doing it would be to sort the array, then to read the middle index, but it's inefficient. The first step of the quick sort algorithm is to choose the pivot index and move all the smaller elements to the left, meaning that if after doing this, you have split your array in 2 equal parts, it's done. You don't need to go any further. The problem is that you may not have the middle index in one guess, so you need to repeat but only on the largest part that you have on average. You will not have to sort everything, so you will go faster.

```java
// 1 5 3 0 2 6 8 3 2 5 9 
// 1 5 3 0 2 3 2 5 6 8 9 // bad luch
// 1 2 3 0 2 3 5 5 6 8 9 // better!
```

One last word; you can use better strategies if what you need is just something that is close enough. That can be useful, especially if you have a lot of data.
</details>

## 246. How is the toArray() method working?
<details>
  <summary>Short Answer</summary>

There are several toArray() methods; on Collection, Streams and specialized Streams.
</details>
<details>
  <summary>Less Short Answer</summary>

On specialized Streams toArray() builds an array with your number in it, plain and simple. On `Stream<T>`, toArray() builds an array of Objects, but you can also pass a supplier of the given type to produce an array of that type. On Collections, toArray() does the same but it can also take an array of the given type.

```java
int[] ints = IntStream.of(1, 2, 3).toArray();
long[] longs = LongStream.of(1L, 2L, 3L).toArray();
double[] doubles = DoubleStream.of(1D, 2D, 3D).toArray();

Object[] strings1 = Stream.of("one", "two", "three").toArray();
String[] strings2 = Stream.of("one", "two", "three").toArray(String[]::new);

Object[] strings3 = List.of("one", "two", "three").toArray();
String[] strings4 = List.of("one", "two", "three").toArray(new String[0]);
String[] strings5 = List.of("one", "two", "three").toArray(new String[3]);
```

One last word; for Collections passing an empty array may actually be a better idea than passing an array of the right size. This could has to do with the fact that an array must first be filled with zeros, but as usual when it comes to performance measure, don't guess
</details>

## 247. What is an unnamed variable?
<details>
  <summary>Short Answer</summary>

A variable that has no name.
</details>
<details>
  <summary>Less Short Answer</summary>

What could be the use of such a variable? Well, with record patterns you create pattern variable when you deconstruct a record. Creating such variables calls the accessors of your record, which may be costly. So, if you don't need them, you can declare them as unnamed, and they will not be created. You can also use these unnamed variables in Lambda expressions or when you catch exceptions.

```java
record Circle(Point center, double radius) {
    var surface = switch (object) {
        case Circle(Point p, double r) -> Math.PI * r * r;
        // more cases
    };
}

var map = new HashMap<Integer, String>();
List.of("one", "two", "three")
        .forEach(e -> map.computeIfAbsent(e.length(), _ -> new ArrayList<>())
        .add(e)

try(var lines = reader.lines()) {
    // analyze lines
} catch (IOException _) {
    // it failed
}
```

One last word; for record deconstruction, using unnamed variables may also hide a change in your model as well as the use of the var keyword, by the way, so be aware of that before using this feature.
</details>

## 248. What does the reversed() method do?
<details>
  <summary>Short Answer</summary>

It reverses a List.
</details>
<details>
  <summary>Less Short Answer</summary>

Actually, one of the method brought to you by the SequencedCollection API, and this method returns you a view on your SequencedCollection. Since it is a view, if the underlying SequenceCollection is modified, you will see this notification. Note that, for a list this reversed view is also modifiable. Modifying it modifies the underlying list. If what you need is a copy and not a view, you can still pass it to `List.copyOf()` that will happily copy it for you.

```java
var ints = new ArrayList<>(List.of(1, 2, 3, 4));
println(ints);
println(ints.reversed());
ints.add(2, 10);
println(ints.reversed());
// > [1, 2, 3, 4]
// > [4, 3, 2, 1]
// > [4, 3, 10, 2, 1]
ints.reversed().add(2, 10);
println(ints);
// [1, 2, 10, 3, 4]

var copy = List.copyOf(ints.reversed());
```

One last word; be careful though because `List.copyOf()` does not accept null values. Why would you put null values in your collections?
</details>

## 249. Why Java doesn't allow variable capturing?
<details>
  <summary>Short Answer</summary>

Because it would have changed the concurrent programming model.
</details>
<details>
  <summary>Less Short Answer</summary>

A lambda can only capture a final variable, that is a value. It cannot capture a modifiable local variable. If it had been allowed, since this lambda can escape the method it is declared in and sent to different threads it would have exposed these local variables to different threads and then to race conditions, something that does not exist in Java, so the decision was; You can only capture values, not modifiable variables.

```java
void process() {
    int count = 12;
    count++;
    
    // does not compile!
    return () -> count;
}
void process() {
    int count = 12;
    // compiles because
    // count is efficiently final
    return () -> count;
}
```

One last word; there are JVM-based languages that allow the capturing of local variables in lambdas. But when it comes to race conditions, you're on your own.
</details>

## 250. What is a blocking call?
<details>
  <summary>Short Answer</summary>

Something you want to avoid.
</details>
<details>
  <summary>Less Short Answer</summary>

How much time does it take to process a network request/response cycle? Creating a request and analyzing a response takes in the order of the microseconds. Waiting for a network response to come takes in the order of the milliseconds, so it is a thousand times slower. Blocking means that during this time, the threat that is running your request is waiting, doing nothing. It could handle about a thousand requests construction or response analyzes, but it does not.

```java
// 1 microsec to execute this
var jsonRequest = buildRequest();

// 1_000 microsec to get the response during which the thread is doing nothing.
var json = send(jsonRequest);
// 1 microsec to analyze json
var response = analyze(json);

// works fine in virtual threads
```

One last word; the existing solution to overcome this problem is to use reactive programming and avoid the writing of blocking code. The future is to write blocking code but in virtual threads but that will be for another.
time
</details>

## 251. What is a Predicate?
<details>
  <summary>Short Answer</summary>

A Functional interface.
</details>
<details>
  <summary>Less Short Answer</summary>

This interface defines a `test()` method that takes an object and that returns a boolean. It is used in several places in the stream API and the Collections Framework. For instance, in the `filter()` method that can filter a Stream or in the `Collection.removeIf()` method that will remove elements from a Collection. This interface defines default methods to combine predicates with `AND` and `OR`. You can also negate a Predicate with the `negate()` method or the `not()` method which is a factory method that takes another predicate.

```java
interface Predicate<T> {
    boolean test(T t);
}
Predicate<Integer> isPositive = i -> i > 0;
Predicate<String> isEmpty = String::isEmpty;
Predicate<String> isNull = Objects::isNull;
Predicate<String> notNullNotEmpty = Predicate.not(isNull.or(isEmpty));
```

One last word; it is one of the 4 fundamental Functional Interfaces that you need to know, `Consumer`, `Supplier`, `Function` and `Predicate`.
</details>

## 252. What is a WeakHashMap?
<details>
  <summary>Short Answer</summary>

A Map.
</details>
<details>
  <summary>Less Short Answer</summary>

The keys of a WeakHashMap are weak references which can be garbaged if it is not used by anything in your application. Meaning that the size of this map may decrease over time without your application ever calling `remove()`. This is very useful to create caches for instance, because you can add key-value pairs in a WeakHashMap and if at some point your application is running low on memory, the garbage collector can just remove the ones that are not used.

```java
var map = WeakHashMap.<Integer, String>newWeakHashMap(50);
map.put(1, "one");
map.put(2, "two");
map.put(3, "three");
// do a lot of stuff
map.size(); // <- can be < 3!
```

One last word; values in a WeakHashMap are stored using strong references. So if your value has a strong references on its key, your weak hashmap will just behave as a regular HashMap. So, don't do that.
</details>

## 253. How can you use a Collector outside of the Stream API?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

A Collector is built on 4 elements. `a supplier`, `an accumulator`, `a combiner`, and `a finisher`. You can apply these elements on a List, for instance. First, you need to create the mutable container. Second, you can accumulate the element of this List in it using the accumulator. And once this is done, you need to call the finisher on the result if you have one, and you're done.

```java
Collector<String, StringBuilder, String> joiner = Collector.of(
    StringBuilder::new,
    StringBuilder::append,
    StringBuilder::append,
    StringBuilder::toString);
var strings = List.of("1", "2", "3");
var sb = joiner.supplier().get();
strings.forEach(s -> joiner.accumulator().accept(sb, s));
var result = joiner.finisher().apply(sb);

//> "123"
```

One last word; Collectors do not depend on the stream API, so you can use them independently. And it's a very powerful API that can model complex processing, just as gatherers. But that will be for another time.
</details>

## 254. What is a StampedLock?
<details>
  <summary>Short Answer</summary>

A lock with an optimistic read mode, among other things.
</details>
<details>
  <summary>Less Short Answer</summary>

A StampedLock locked has 3 modes, `exclusive write` and `non-exclusive read`, which are the 2 modes of `ReadWriteLocks`, plus a third one, `optimistic read`. The stamp you get when you call one of the `lock()` methods must be provided to unlock this StampedLock. Optimistic reads are interesting but also fragile. You need to acquire the lock, check if it is non-zero, read what you need, and then validate what you just read to make sure no write was done from another thread.

```java
var stampedLock = new StampedLock();
var stamp = stampedLock.writeLock();

try {
    // exclusive  write  
} finally {
    stampedLock.unlockWrite(stamp);
}

try(for(;; stamp = stampedLock.tryOptimisticRead()) ){
    if(stamp == 0L)
        continue: retry;
    // read what you need
    if(!stampedLock.validate(stamp))
        continue: retry;
} finally {
    stampedLock.unlockRead(stamp);
}
```

One last word; locks obtained from StampedLock can also be upgraded. For instance, from read lock to write lock.But that will be for another time.
</details>

## 255. How can you create multi-dimensional arrays?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There is a syntax to create and use arrays with multiple dimensions. But under the hood, what you get is an array of references to other arrays that can be stored anywhere in the memory of your application. It is actually working in that way. First, you create an array of references then for each of them, you create another array of the right size. And by the way, this size can vary from one array to the other.

```java
int[][] ints = new int[10][10];
ints[5][5] = 1;

int[][] ints;
ints = new int[10][];

for(int[] subarray: ints) {
    subarray = new int[10];
}
```

One last word; There is no way you can automatically map a large contiguous region of memory to a multi-dimensional array as you can do it in C, for instance. If this is what you need, you will have to write some code.
</details>

## 256. How can you stream the content of a directory?
<details>
  <summary>Short Answer</summary>

There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The method you want to call is `newDirectoryStream()` declared on the Files factory class. It returns a `DirectoryStream` object. This object is not a Stream but an Iterable. So you can get an Iterator from it. This iterator gives you the guarantee that a call to `next()` that follows a call to `hasNext()` that returned true will not fail. Which when you think about the concurrent nature of file systems is not obvious. Note that the directory you stream is not frozen while you iterate on its content. What you get is the content of that directory. Subdirectories are not explored.

```java
var dir = Path.of(...);
try(var paths = Files.newDirectoryStream(dir)) {
    for(vat path: paths) {
        // do something
    }
} // needs to be closed
```

One last word, you can also pass a filter to the construction of this object to list all the files of a certain type for instance.
</details>

## 257. What is a stack trace?
<details>
  <summary>Short Answer</summary>

An Array.
</details>
<details>
  <summary>Less Short Answer</summary>

All the Exception classes extend Throwable. And when you create an instance of such an object, an array is created that contains all the methods that call the line of code on which this exception was created. Note that this array is filled when the exception is created. Reason why, if you create an exception to report an error and throw it, you'd better call throw new so that the stack trace that you get take you to the right place in your application.

```java
1: var t = new Throwable();
2:
3:
4:
5: t.printStackTrace();
6:
// > java.lang.Throwable at Main.main(Main.java:1)
```

One last word, sometimes the stack trace does not contain all the stacked frames. In extreme cases, you may even have no stack frame at all. That may happen if the VM has no stack trace information.
</details>

## 258. How can you read a ZIP file with the FileSystem API?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Java NIO gives you a `FileSystem` abstract class to model file systems, and one of them can access JAR files that are used in Java applications. You can create such a file system on a zip file and then use it to create files, directories, with the classical Java I/O and NIO patterns and you can do the same to read them. It's exactly like you were writing or reading from a regular disk file system.

```java
var uri = URI.create("jar:file:/dir/archive.zip");
var env = Map.of("create", "true");
try (
    var zipfs = FileSystems.newFileSystem(uri, env);
    // then decorate writer
    var writer = Files.newBufferedWriter(zipfs.getPath("/").resolve("hello.txt"));
) {
    // user writer
}
```

```java
try (
    var zipfs = ...;
    var writer = ...;
    // then decorate writer
    var printWriter = new PrintWriter(writer);
) {
    printWriter.println("Hello World!");
    Path newDir = zipfs.getPath("/").resolve("new-dir");
    Files.createDirectories(newDir);
}
```

```java
try (
    var zipfs = ...;
    var writer = ...;
    Files.list(zipfs.getPath("/").resolve("hello.txt"));
) {
    lines.forEach(System.out::println);
}
```

One last word, as you know, Path objects are actually bound to a specific file system. So when using this pattern, you need to use Path objects or File objects, but created from Paths.
</details>

## 259. Is the String Class an Immutable Class?
<details>
  <summary>Short Answer</summary>

That's actually a trick question. And the correct answer is no.
</details>
<details>
  <summary>Less Short Answer</summary>

You probably think that the string class is a non-modifiable class, which is partly true. What is true is that once you fix the value of a string of characters, you cannot change it. All the methods of the String class, like `toUpperCase()` or `substring()`, actually return another String object that wraps a different array. But there is a mutable field in the string class, which holds the hash code of that string object. This hash code is cached in a field.

```java
class String {
    private final byte[] value;
    private int hash; // mutable field
    
    public String toUpperCase() {
        // some complex computations
        return new String(...);
    }
    
    public String substring() {
        // some complex computations
        var newValue = Arrays.copyOfRange(...);
        return new String(newValue);
    }
    
    public int hashCode() {
        if (hash == 0 && !hashIsZero) {
            // compute hash code
            hash = computedHash;
        }
        return hash;
    }
}
```

One last word, this mutable field makes it so that a String cannot be made a value object with Valhalla. Unless it is changed, but that will be for another time.
</details>

## 260. What is a Virtual Thread?
<details>
  <summary>Short Answer</summary>

A class, that is not public.
</details>
<details>
  <summary>Less Short Answer</summary>

Virtual Threads are an amazing addition to the JDK21. A Virtual Thread is a wrapper on a task you want to submit to a regular thread. This task can be modeled by a Runnable or a Callable. Formally, Virtual Threads can be mounted and unmounted on regular threads, so that they can execute the task that they wrap. And when your task blocks, like when it is waiting for data from the network, the NIO API unmounts the Virtual Thread so that the regular Thread is not blocked. Being able to unmount a task from a Thread was not possible in Java before Virtual Threads, and that's a game changer.

```java
var task = // runnable
var thread = Thread.ofVirtual()
    .unstarted(task);
// this is virtual thread
// task SHOULD be blocking!
thread.start();

var executor = Executors.newVirtualThreadPerTaskExecutor();
// executed in a virtual thread
// task SHOULD be blocking!
var future = executor.submit(task);
```

One last word, Virtual Threads are made to wrap blocking tasks. Forget about using them for anything else.
</details>

## 261. How can you represent time?
<details>
  <summary>Short Answer</summary>

There is a class for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The problem is that there are in fact 2 of them; `java.sql.time` that extends `java.sql.Date` and LocalTime, which is the one you should favor. A LocalTime models an hour, minute, second with a nanosecond precision and with no time zone information. And it's an immutable class. You have factory methods to create a LocalTime, accessors to read the time it carries, methods to create another LocalTime from the one you have, and even with the methods. Neat.

```java
var now = LocalTime.now();
var time1 = LocalTime.of(
    9,  //hours
    15, //minutes
    43  //seconds
);
var minutes = time1.getMinute();
var time2 = time1.plusHours(2);
var time3 = time1.withMinutes(30);
```

One last word, LocalTime is now a value-based class, which is a Valhalla notion. Among other restrictions, you should not synchronize on it. That will be for another time.
</details>

## 262. What is mapMulti()?
<details>
  <summary>Short Answer</summary>

A method from the Stream interface.
</details>
<details>
  <summary>Less Short Answer</summary>

mapMulti() allows you to flat-map a stream without having to create intermediate Streams object, which can be an overhead in your data processing pipeline. You need to call mapMulti() with a lambda that takes 2 arguments; the element of the stream you need to process and an object that models the downstream. When you want to pass an object to the downstream, you need to call `downstream.accept()`. You can call accept() any number of times or not call it at all.

```java
var ints = List.of(1, 2, 3, 4);
var stream = ints.stream().mapMulti((elt, downstream) -> {
    if (elt % 2 == 0) {
        downstream.accept(elt);
        downstream.accept(elt);
    }
});
var result = stream.toList();
// > [2, 2, 4, 4]
```

```java
var ints = List.of(1, 2, 3, 4);
Stream<Object> stream = ints.stream().mapMulti((elt, downstream) -> {
    if (elt % 2 == 0) {
        downstream.accept(elt);
        downstream.accept(elt);
    }
});
List<Object> result = stream.toList();
// > [2, 2, 4, 4]
```

One last word, you need to specify the type of the object you are pushing to the downstream when you call mapMulti(). If you don't, this method will return a stream of objects. Usually, it's not what you want.
</details>

## 263. What is a ConcurrentMap?
<details>
  <summary>Short Answer</summary>

An interface.
</details>
<details>
  <summary>Less Short Answer</summary>

The ConcurrentMap interface has a double rule of defining thread-safety and the atomicity of some operations on Map. It has 2 implementations in a JDK; `ConcurrentHashMap` and `ConcurrentSkipListMap`. Each method defined in this interface can be specified to be atomic. That's the case for `putIfAbsent()` for instance, which cannot be interrupted between the checking of the absence of the key and the binding of this key to the value you provide. Atomicity may also apply to some methods of the Collections you can get from this map; `values()`, `keySet()` or `entrySet()`.

```java
interface ConcurrentMap {}
interface ConcurrentHashMap extends ConcurrentMap {}
interface ConcurrentSkipListMap extends ConcurrentMap {}

putIfAbsent(K key, V value) {
    // equivalent to:
    if(!map.containsKey(key)) {
        return map.put(key, value);
    } else
        return map.get(key);
    // but atomic
}
```

One last word; be careful because some concurrent maps do not accept null keys. Why would you put null keys in a Map?
</details>

## 264. How can you access the off-heap memory?
<details>
  <summary>Short Answer</summary>

There is a whole API for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are 2 APIs in fact to do that. The first one is really old from Java 4 in 2002 and it's the `ByteBuffer` class. The Panama project brought new patterns to access the off-heap memory based on the use of an `Arena` object. From an Arena, you can get Memory Segments and then read and write data from them. You can do so directly with an offset or with an index. You can also map them to file just like you could with ByteBuffers.

```java
try(var arena = Arena.global()) {
    MemorySegment segment = arena.allocate(1_024L);
    segment.set(
        ValueLayout.JAVA_INT, // Layout
        4L,     // offset
        314     // value
    );
    var value = segment.get(
        ValueLayout.JAVA_INT, // Layout
        4L // offset
    );
}
```

```java
var path = ...;
try(var arena = Arena.global();
    var channel = FileChannel.open(path, ...)) {
    ByteBuffer buffer = channel.map(
        MapMode.READ_ONLY, 
        0, channel.size());
    MemorySegment segment = channel.map(
        MapMode.READ_ONLY, 
        0, channel.size(),
        arena);
}
```

One last word, `ByteBuffers` are indexed with integers and `MemorySegments` with longs. You can also define layouts on them to access their content in a structured way, but that will be for another time.
</details>

## 265. What is a SIZED stream?
<details>
  <summary>Short Answer</summary>

A stream that will produce a known number of elements.
</details>
<details>
  <summary>Less Short Answer</summary>

SIZED is actually a characteristic of a stream. You can read these characteristics from the Spliterator your stream is built on. When you open a stream on a Collection because you know the size of the Collection, you also know that this stream will produce this number of elements. In the case you stream the elements you get when you split a String with a regular expression, it's not the case. So that stream is not SIZED.

```java
var ints = List.of(1, 2, 3, 4);
var stream = ints.stream();
var sized = (stream.spliterator().characteristics() & Spliterator.SIZED) > 0;
// > true

Pattern.compile(" ")
       .splitAsStream(someText);
var sized = (stream.spliterator().characteristics() & Spliterator.SIZED) > 0;
// > false
```

One last word; these characteristics are used to optimize your streams. For instance, calling `toList()` can directly create an array of the right size without having to do any resizing. Neat!
</details>

## 266. What is a deserialization filter?
<details>
  <summary>Short Answer</summary>

It is a filter that you can declare to prevent the deserialization of specific classes.
</details>
<details>
  <summary>Less Short Answer</summary>

Deserialization an unknown stream of data is inherently a dangerous activity. A deserialization filter can prevent instances of classes and graphs of object that are too deep or too complex from being deserialized. You need to implement the `ObjectInputFilter.checkInput()` method with the information you need on the data stream. You can then return a Status that can be ALLOWED, REJECTED or even UNDECIDED.

```java
ObjectInputFilter filter = filterInfo -> {
    // analyze filterInfo for
    // - serial class
    // - depth
    // - references
    // - array Length
    // - stream bytes
    
    // return a status
    // can be
    // ALLOWED REJECTED UNDECIDED
    return Status.REJECTED;
};

// set the filter
ObjectInputFilter.Config.setSerialFilter(filter);
```

One last word; serialization is the source of many security issues. Using records can prevent some of them, so use them wherever you can.
</details>

## 267. How can you get the class of a primitive type?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Primitive types are associated with classes that you need when you want to get a method from a class using the Reflection API. You can use the `int.class` syntax that gives you a class of Integer. But the JDK 22 added a new method on the Class class: called `forPrimitiveName()` that takes the primitive type as a string of characters and that returns you the same object.

```java
class Box {
    int x;

    public void setX(int x) {
        this.x = x;
    }
}
var method = Box.class.getMethod("setX", int.class);
// > void org.paumard.Box.setX(int)
```

```java
Class<Integer> intClass = int.class;
Class<Integer> sameIntClass = Class.forPrimitiveName("int");
```

One last word; so far primitive types are different from object types. This may change in the future once the value types from Valhalla make it to the JDK. You'll even be able to define your own primitive type like floats on 16 bits, but that will be for another time.
</details>

## 268. Why do you need Optional?
<details>
  <summary>Short Answer</summary>

To tell that a method cannot return anything.
</details>
<details>
  <summary>Less Short Answer</summary>

There are cases where you need that. And returning void or null does not tell that you cannot return anything. It's a way of returning nothing, which is different. Because a stream can be computed in parallel, the reduction operation has to be associative. If it was not, the result of your operation would depend on the order in which it has been computed. But then a stream can be empty. What could be the result of the reduction of an empty stream? Well, it has to be the identity element of your reduction operation. But now, what can you do for Min or Max or any reduction that does not have any identity element? The choice is to return an optional that can be empty.

```
A = {1, 2, 3}
B = {4, 5, 6}
C = A U B
Max(C) = Max(Max(A), Max(B))
```

```
A = {}
B = {1, 2, 3, 4, 5, 6}
A U B = B
Max(Max({}), Max(B)) = Max(B)

So Max({}) = Id(Max)
```

One last word. Using optionals in any other context is usually a bad idea. Don't do that.
</details>

## 269. What is a Function?
<details>
  <summary>Short Answer</summary>

A functional interface.
</details>
<details>
  <summary>Less Short Answer</summary>

A Function maps an object of a given type to an object of another type. It is used by the `map()` method of the stream interface. The Function interface also defines a method to chain and compose functions. It also defines a factory methods that return the identity function. There are also specialized functions to avoid the boxing of primitive types when you want to process numbers and the Unary Operator, that is a Function that does not change the type.

```java
interface Function<T, R> {
    R apply(T t);
}
Function<String, Integer> f1 = s -> s.length();
Function<Integer, String> f2 = i -> "" + i;
Function<Integer, String> f3 = f1.andThen(f2);

Function<String, String> id = Function.identity();
ToIntFunction<String> f5 = s -> s.length();
UnaryOperator<String> f6 = s -> s.toLowerCase();
```

One last word; Function is part of the 4 fundamental Functional Interfaces of the JDK; `Consumer`, `Supplier`, `Predicate` and `Function`. And yes, it's okay to add `Runnable` to the lot, even if Runnable was there long before Java 8.
</details>

## 270. What is a Spliterator?
<details>
  <summary>Short Answer</summary>

An interface.
</details>
<details>
  <summary>Less Short Answer</summary>

A Spliterator is an object on which a stream is built. It has a number of methods to traverse the element of the source, to partition them, and to get information on the source. Writing your own spliterator is not an easy task, and you need to be careful about the behavior of each method. Fortunately, there are many examples in the JDK itself to help you. You can check for instance the `ArrayListSpliterator` or the `HashMap.KeySpliterator` which is the Spliterator of the HashSet.

```java
interface Spliterator<E> {
    boolean tryAdvance(Consumer);
    void forEachRemaining(Consumer);
    Spliterator<E> trySplit();
    
    long getExactSizeIfKnown();
    long estimateSize();
    int characteristics();
}
```

```java
class ArrayList<E> {
    final class ArrayListSpliterator<E> {}
}
class HashMap<K, V> {
    Spliterator<K> spliterator() {
        return new HashMap.KeySpliterator<>(...);
    }
}
```

```java
class Pattern {
    Stream<String> splitAsStream(String input) {
        class MatcherIterator implements Iterator<String> {
            ...
        }
        return StreamSupport.stream(
            Spliterators
                .spliteratorUnknownSize(
                  new MatcherIterator(input), ...);
    }
}
```

One last word, a spliterator can produce an unbound number of elements, and you can produce them lazily. You can check the `RandomIntSpliterator` or the `MatcherIterator` used in the `Pattern.splitAsStream` method.
</details>

## 271. What is a value-based class?
<details>
  <summary>Short Answer</summary>

A class that wraps a value.
</details>
<details>
  <summary>Less Short Answer</summary>

There are several examples of value-based classes in the JDK. Integer, Double and all the classes that wrap primitive types are all value-based classes. All the classes of the Date and Time API are also value-based classes as well as others like Optional for instance. A value-based class can only carry some non-modifiable information, thus its name. And since its instances should behave as values, you should not use anything related to their identity, that is their address in memory. Things like `==` (equal equal) or identity hash code, or synchronization should not be used and will fail at some point.

```java
@ValueBased
class Integer{}

@ValueBased
class Double{}

@ValueBased
class Instant{}

@ValueBased
class Optional{}
```

```java
var i = Integer.valueOf(10);
var j = Integer.valueOf(20);

// NOPE!!!
boolean b = (i == j);

// NOPE!!!
int hashCode = System.identityHashCode(i);

// NOPE!!!
synchronized(i) {}
```

One last word; String is not a value-based class. First, it is not fully un-modifiable. It carries this hashCode field that is not final. And second, it may wrap a very large array of bytes that does not fit well with this notion of value-based class.
</details>

## 272. What is a non-null stream?
<details>
  <summary>Short Answer</summary>

A stream with the characteristics NON_NULL.
</details>
<details>
  <summary>Less Short Answer</summary>

NON_NULL is a characteristic that stream may have, if you have the guarantee that this stream is built on a source that cannot produce any null element. You can check these characteristics through the Spliterator your stream is built on by calling it `hasCharacteristics()` method for instance. You can rely on these characteristics when you need to collect your elements in a container for instance, that does not accept null values which is the case for most Concurrent Collections or ConcurrentHashMap.

```java
var pattern = Pattern.compile(" ");
var stream = pattern.splitAsStream("one two three four");
var isNonNull = stream.spliterator().hasCharacteristics(Spliterator.NON_NULL);
// > true
```

One last word; avoiding null values in your data processing pipelines is something you should aim for. It will make your life so much easier.
</details>

## 273. What is a fail-safe iterator?
<details>
  <summary>Short Answer</summary>

Something that does not exist in Java.
</details>
<details>
  <summary>Less Short Answer</summary>

A failsafe Iterator describes a specific behavior when you iterate on a Collection that is modified while you iterate over it. Usually this modification is not done through the iterator itself from java.util. Doing that results in a `ConcurrentModificationException` to be thrown. This is called the fail-fast behavior. Concurrent Collections usually have a different behavior called weakly consistent. `CopyOnWriteArraylist` has yet another behavior called `Snapshot`. Its modification creates a copy, so you can keep iterating on your own version of this CopyOnWriteArraylist without any problem.

```java
var ints = new ArrayList<>(List.of(1, 2, 3, 4));
var iterator = ints.iterator();
println(iterator.next());
ints.add(5);
// > fails fast: throws a ConcurrentModificationException
```

One last word; be careful because this ConcurrentModificationException that you get has in fact nothing to do with Concurrency. Everything is usually happening in the same thread.
</details>

## 274. How can you create a sealed type without permits?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

A sealed type needs to know its permitted extensions at compile time and all these extensions need to live in the same compilation unit, that is in the same package or if you're using the Java module system in the same module. Instead of declaring your extending types in separate class files, you can declare them as member types and in that way, the permits close becomes optional. The compiler assumes that all the member types that extend your seal type are permitted. This is a very convenient way of organizing your codebase, especially if you need to conduct a refactoring at some point.

```java
sealed interface ServiceResponse permits Result, ResourceNotFound, ServerError {}
// All classes are declared in their own class file in the same package or module

sealed interface ServiceResponse {
    record Result(String payload) implements ServiceResponse {}
    record ResourceNotFound() implements ServiceResponse {}
    record ServerError(String message) implements ServiceResponse {}
}
// No explicit permits needed
```

One last word; sealed interfaces implemented by records are a very powerful feature, used in Data-Oriented Programming, but that will be for another time.
</details>

## 275. What is heap pollution?
<details>
  <summary>Short Answer</summary>

A problem you can easily avoid.
</details>
<details>
  <summary>Less Short Answer</summary>

Heap pollution has to do with generics and raw types. If you declare a List for instance, with a raw type, that is, you omit to give a value to the type parameter, you may get an exception, usually a `ClassCastException`. So don't do that. Even if you declare a List of Strings, you can still add integers to it by using raw types. This is, of course, stupid and the compiler gives you hints about that by issuing warnings. But because of backward compatibility, raw types are legal, so you can still use them.

```java
void someLegacyMethod(List list) {
    // Legacy use of raw types :( 
    list.add("one");
}
var ints = new ArrayList<Integer>();
someLegacyMethod(ints);
// now you have a string in ints!

// i is an Integer
// following your list declaration
var i = ints.iterator().getFirst();
// > ClassCastException!
```

One last word; sometimes it may look easier to use raw types because generics are complex. That's always a mistake. Don't do that.
</details>

## 276. What is an Arena?
<details>
  <summary>Short Answer</summary>

An interface.
</details>
<details>
  <summary>Less Short Answer</summary>

An arena is the object you need to use to create memory segments in the memory part of the Foreign Function and Memory API. An arena is responsible for allocating this memory segment and controls how your application is using it. An arena is AutoClosable and when closed, it deallocates all the Memory Segments it created. It can control if your read and write operations are within the boundaries of this Memory Segment and what thread is accessing it.

```java
try(var arena = Arena.ofConfined()) {
    var segment = arena.allocate(1_024L, 8L);
}
// deallocates the segment on close
```

```java
// Use in mono-thread
var a1 = Arena.ofConfined();

// Use in multi-thread
var a2 = Arena.ofShared();

// Models the global memory can not be closed
var a3 = Arena.global();

// Managed by Garbage Collector can not be closed
var a4 = Arena.ofAuto();
```

One last word; there are 4 different Arenas in the JDK, all with different behaviors. Your preferred choice should be `Arena.ofConfined()` or `Arena.ofShared()` in a multi-threaded environment. And you can even create your own Arena in case you need it.
</details>

## 277. What is thread pinning?
<details>
  <summary>Short Answer</summary>

Something you want to avoid.
</details>
<details>
  <summary>Less Short Answer</summary>

Thread pinning is an issue that came with `Virtual Threads`. Virtual Threads are executed by regular threads called carrier threads in this context. And when a Virtual Threads executes a piece of code that is blocking, it is unmounted from its carrier thread. When the data it is waiting for is available then this Virtual Threads is mounted again, but the trick is that it can be mounted on a different carrier thread. Now, C or C++ code have access to addresses on the stack. So a Virtual Threads cannot be unmounted if it is running any native code that would just corrupt these addresses. This is what pinning is. It is the feature that prevents the unmounting and remounting cycle.

One last word; in the first version from the JDK 21, Virtual Threads were also pinned if they were executing a synchronized block. But this one has been fixed in the JDK 24.
</details>

## 278. What is a Skip List?
<details>
  <summary>Short Answer</summary>

A nifty structure to create lists.
</details>
<details>
  <summary>Less Short Answer</summary>

One of the bad things of LinkedLists is that accessing an element by its index has a big of n(`O(n)`) complexity. A Skip List adds an internal structure that reduces this complexity to `O(log(n))`, which is much faster. The `log(1000)` is roughly 10 in base 2. This structure relies on the fact that elements you store are Comparable. It creates fast lanes to quickly move to the element you need. When you add or remove elements from a Skip List, this structure is updated so that it's always balanced, well, as much as possible. Skip List have been used in the JDK to implement the `ConcurrentSkipListSet` which is a Set, and even a `NavigableSet` and `ConcurrentSkipListMap` which is a Map and even a `NavigableMap`.

One last word; both structures are concurrent and built on the use of Atomic References. You can go and check this source code. It's interesting.
</details>

## 279. What is Scalarization?
<details>
  <summary>Short Answer</summary>

An optimization that consists in not creating the object declared in your code.
</details>
<details>
  <summary>Less Short Answer</summary>

Take the example of joining strings of characters. As we all know, running this code in a naive way would lead to the creation of a bunch of intermediate strings that are actually not used by your code. Well, the same could happen in this case. You end up creating a bunch of Population objects that you don't need. Since these object are not escaping the method they are created in, the simple optimization could be to avoid creating them, and just using the value they carry. This is what is called `scalarization`. You replace your object with the numbers you need to conduct your computations.

```java
var strings = List.of(/*many strings*/);
var joining = "";
for (var s: strings) {
    joining += s;
}
```
```java
record Population(int n) {
    Population add(Population other) {
        return new Population(this.n + other.n);
    }
    static Population sum(List<Population> pops) {
        var sum = new Population(0);
        for (var pop: pops) {
            sum = sum.add(pop);
        }
    }
}
```

One last word; believe it or not, this is what `Valhalla` is already doing. Just make this Population record a value type and you will get free scalarization. Neat.
</details>

## 280. How is the Collectors.joining() working?
<details>
  <summary>Short Answer</summary>

Let us skip the short answer.
</details>
<details>
  <summary>Less Short Answer</summary>

First, it creates an internal mutable container that is a `StringBuilder`. Second, it accumulates the element produced by your stream in this StringBuilder. If you pass the separator prefix or a suffix, then they are added to this StringBuilder too. And third, once all the elements of the stream have been consumed, it calls `toString` on its internal StringBuilder and returns this result. If you want to write your own Collectors, taking a look at how this one is working is interesting because it has the three elements a collector has; `initializer`, `accumulator` and `finisher`. It also has a `Combiner`, but I'm not sure that you want to use this joining Collector in a parallel stream. And there is this `CH_NOID` meaning that this collector has no characteristics.

```java
static Collector<CharSequence, ?, String> joining() {
    return new CollectorImpl<>(
        StringBuilder::new,
        StringBuilder::append,
        (sb1, sb2) -> {
            sb1.append(sb2);
            return sb1;
        },
        StringBuilder::toString,
        CH_NOID
    );
}
```

One last word; `Collectors.joining()` works only on a Stream of String of characters. Your compiler will tell you if you try to collect a stream of the wrong type.
</details>

## 281. How can you split a string of characters?
<details>
  <summary>Short Answer</summary>

There are several patterns for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Choosing the right pattern depends on how you want to split your string of characters. And if you think you're going to use all the elements or if you think you must be needing just the first ones. In case you need all the elements, then the good old `string.split()` split pattern creates an array with what you need in it. And in case you just need the first ones, or you're running in an environment where the memory is tight, then you could prefer a pattern that splits your string lazily, like patterns `.splitAsStream()`.

```java
var text = ...;
// The string is split upfront
String[] elements = text.split(";");

// First: create a Pattern on a regex;
var pattern = Pattern.compile(";");

// Second: lazily split the string
pattern.splitAsStream(text);
```

One last word; depending on what you want to do, you may find analyzing your string with regular exceptions and named groups useful. It is a little tricky to set up. Regular expressions are not easy, but super powerful. But that will be for another time.
</details>

## 282. What is a Parallel Stream?
<details>
  <summary>Short Answer</summary>

A stream that is processed in parallel.
</details>
<details>
  <summary>Less Short Answer</summary>

Creating a parallel stream is super simple. You just need to call `parallel()` on your stream and you're done. The internal algorithm will then split your data in two chunks and process each of them in its own thread. Then each chunk may be split again and again and again until the algorithm decides that the chunk it has is small enough to be processed entirely. All these mechanics is managed by the stream API. You do not need to worry about anything, including race conditions, visibility issues, and the like. As long as you're not doing any side effect in your stream pipeline, you're safe. You know that side effects in a stream pipeline is a bad idea, don't you?

```java
var strings = /*many strings*/;
strings.stream()
        .parallel()
        // your processing follows
```

One last word; there are good use cases for parallel streams and bad use cases. If your processing is not a good use case, then you may hurt your performance instead of improving them. As always, when it comes to performance, measure, don't guess.
</details>

## 283. What set operations are supported by the Collections Framework?
<details>
  <summary>Short Answer</summary>

Actually all of them. Union, intersection, and set difference.
</details>
<details>
  <summary>Less Short Answer</summary>

These operations are defined in the Collection interface. `addAll()` is the union, `removeAll()` is the set difference, and `retainAll()` is the intersection. These methods take another collections as a parameter, mutate the Collection you are invoking the method on, and return a boolean that is true if the collection was mutated. If you plan to use these operations in your application, you need to choose your implementation wisely. As they do not perform the same, `removeAll()` calls remove on all the elements of your other collection, which is not efficient on ArrayList. It is much better on HashSet. And the same goes for `retainAll()`, which calls `contains()` instead of `remove()`. Again ArrayList is not very good at that. HashSet is much faster.

```java
interface Collection<E> {
    boolean addAll(Collection<E> other); // union
    boolean removeAll(Collection<?> c); // set difference
    boolean retainAll(Collection<?> c); // intersection
}
```

One last word; for this kind of operations HashSet is most of the time your best choice, as long as you're okay with its distinct nature.
</details>

## 284. Why is finalization being deprecated?
<details>
  <summary>Short Answer</summary>

Because it was buggy from the beginning.
</details>
<details>
  <summary>Less Short Answer</summary>

Finalization consists in calling the `finalized()` method on an object that is about to be garbaged. This `finalized()` method is defined on the Object class and you can override it. There are 2 main problems with this mechanism. First, the thread that is calling `finalized()` was never specified, and it was never a thread from your application. It is a thread from the Garbage Collector. So if you call `list.clear()` or `map.clear()`, for instance on an ArrayList or a HashMap, then you have a nice race-condition in a `clear()` call, which if you're unlucky, can lead to a nice `NullPointerException`. Second, because you are in the object about to be garbaged, you can actually revive it by storing this into a static field or a static container for instance, which prevents some optimizations at the Garbage Collector level.

```java
class Users {
    private List<User> users = new ArrayList<>();
    void finalize() {
        // ArrayList is not a thread-safe 
        // -> race condition! 
        users.clear();
    }
}
```
```java
class Users {
    private List<User> users = new ArrayList<>();
    void finalize() {
        // ArrayList is not a thread-safe 
        // -> race condition! 
        users.clear();
    }
}
```
One last word, finalization has been deprecated and will be removed at some point. You can use the Cleaner API instead, as a replacement, which is safer and fixes the two issues we just mentioned, but that will be for another time.
</details>

## 285. Should you favor streaming or iterating?
<details>
  <summary>Short Answer</summary>

It really depends on your use case.
</details>
<details>
  <summary>Less Short Answer</summary>

What is important is that you understand the differences between both approaches. You can stream or iterate over your data in a lazy way as long as you write your own iterator. Depending on the processing you need to conduct, streaming may be more readable as you pass your operations and then they are applied to your data by the API. If you iterate yourself, then you need to write all this code explicitly. Streaming allows you to go parallel easily if this is what you need. But there is a caveat. Creating a stream is not free. It has a cost memory-wise and performance-wise.

```java
var users = List.of(...);
double average = users
        .stream()
        //.parallel()
        .filter(user -> user.age() > 20)
        .mapToInt(User::age)
        .average()
        .orElseThrow();
```

```java
var users = List.of(...);
int count = 0;
double sum = 0;
for (var user: users){
    if (user.age() > 20) {
        count++;
        sum += user.age();
    }
}
// if count is not 0
double average = sum / count;
```

One last word; I think you should favor the readability of your code in all cases. As writing readable code makes the long-term maintenance of your application less expensive. Favoring performance is a short-term view and in many cases it is just wrong.
</details>

## 286. What is a MemorySegment?
<details>
  <summary>Short Answer</summary>

An interface.
</details>
<details>
  <summary>Less Short Answer</summary>

Memory segment models the contiguous zone of memory that lives outside of the heap memory of your application. So this memory segment object lives on the heap as any Java object and has an off-heap reference to this piece of memory. A memory segment is created by an Arena object that controls several things. Among them, if you're reading and writing within the boundaries of your segment and from the right threads. Arenas are also responsible for closing your memory segments. A memory segment is indexed by a long, so it can be really large. As of now, it's probably larger than what your machine can give you.

```java
try(var arena = Arena.ofConfined()) {
    // size can be really big!
    var segment = arena.allocate(size);
} // closes the memory segment
```

One last word; you can write structured data in a memory segment that you can stream, which is amazing. All this using the Memory Layout API. We will talk more about it later.
</details>

## 287. What thread does a completable future use?
<details>
  <summary>Short Answer</summary>

There is a default behavior which is to use a thread from the Common Fork/Join Pool.
</details>
<details>
  <summary>Less Short Answer</summary>

The CompletableFuture API allows you to define asynchronous pipelines of operations that are triggered by the API itself. You define this pipeline, pass your operations modeled by lambda expressions and the API processes the data when it is available. It has been designed to be non-blocking and applies the callback-based reactive approach. The thread that is executing your lambda expression is taken from the Common ForkJoinPool but the API accepts executive services for specific operations. In that case, your threads will be used.

```java
CompletableFuture
    // In the Common Fork/Join Pool
    .supplyAsync(() -> sometString)
    // in executor
    .thenApply(s -> s.toLowerCase(), executor)
    // In the Common Fork/Join Pool again
    .thenApply(s -> s.length())
```

One last word; this pool of threads is the same as the one used to run your parallel streams. So if you're using both APIs in your application, you will have a competition on the use of these threads, which may slow down both your streams and your completable futures. You may want to avoid this situation.
</details>

## 288. When is a stack trace created?
<details>
  <summary>Short Answer</summary>

When the exception is created.
</details>
<details>
  <summary>Less Short Answer</summary>

There is no exception to this rule, as all exceptions extend `Throwable`, directly or indirectly, and the stack trace is created when this Throwable is created. This is why, as a rule of thumb, you should always create an exception where you throw it, with a `throw new MyApplicationException` pattern. In that way, the stack trace takes you directly where the error was noticed in your application. This is one of the drawback of the callback-based reactive frameworks. Since the element that calls your lambda is the framework itself, the stack trace takes you in this framework and not in your application, making debug much harder.

```java
int convert(String number) {
    try {
        var result = Integer.parseInt(number);
    } catch (NumberFormatException e) {
        return 0;
        //throw new ConversionException("Cannot convert " + number, e);
    }
    return result;
}
```

One last word; when you re-throw an existing API or language exception in one of your application exception, don't forget to pass the first exception as the cause of your application exception. In that case, you will have both stack tracers making the debug much easier.
</details>

## 289. What's wrong with ThreadLocal?
<details>
  <summary>Short Answer</summary>

Everything.
</details>
<details>
  <summary>Less Short Answer</summary>

In a nutshell, ThreadLocal is an API that was added to the JDK in Java 2, 1998. That is 6 years before the `Executor Service Pattern` was introduced in Java 5, 2004. And the interaction between both pattern does not work so great. A ThreadLocal variable is actually stored in a `HashMap` attached to a thread. So it shares the lifecycle of this thread. If you do not remove your ThreadLocal variables by hand, then they will stay forever, and can be read by any code running in that thread that is any code. That could lead to serious security breaches. Don't do that.

A ThreadLocal variable is mutable. So it prevents the JVM to optimize it making them quite costly in your application. And last but not least, the binding is local to a thread. So if you move from one thread to the other, well, you need to tell that you want to inherit your ThreadLocal variables. But the fact is, you need thread locals, and if you think you don't, your favorite application framework does and uses them heavily.

```java
var t1 = ThreadLocal.withInitial(() -> "Hello");
var service = Executors.newSingleThreadExecutor();
Runnable task = () -> {
    IO.println("TL = " + t1.get());
    tl.set("two");
};
```

```java
IO.println(t1.get());
var f1 = service.submit(t);
f1.get();
var f2 = service.submit(t);
f2.get();
IO.println(t1.get());
// > one
// > TL = one
// > TL = one
// > one
```
One last word; starting with the JDK 25, you can use `ScopedValues` instead of ThreadLocal variables. That fixes all these issues. We will talk more about that in a future.
</details>

## 290. What is a stateful operation?
<details>
  <summary>Short Answer</summary>

A special type of intermediate operation on the stream API.
</details>
<details>
  <summary>Less Short Answer</summary>

Stateful means that there is a state that needs to be carried out from the processing of one element to the other. Being stateful means that the result of this operation depends on the element been processed and some mutable state that lives inside or outside of your stream. For instance, `distinct()` is a stateful operation as it stores all the element it sees in an internal HashSet. So passing an element depends on this element and the content of this HashSet. And the same goes for `limit()` that needs to count the number of elements it processed so far.

```java
interface Stream<E> {
    // adds the elements to a set
    // push the element
    // if not in the set
    Stream<E> distinct();
    
    // counts the elements
    // push them until the Limit
    // is reached
    Stream<E> limit(long maxSize);
}
```

One last word; this mutable state needs to be shared among the different threads processing your stream in the case of a parallel stream. In other words, stateful operations don't play well with parallel streams. You've been warned.
</details>

## 291. How can you format a floating point number?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Java actually supports the same kind of ugly formatting thingy that you can use in C or C++. You know this format with sharp(#) characters and plus(+) and dot(.) and other things and numbers that you never know how it works. Yes, that's the one. To access this formatting thingy, you need to call `printf()` instead of `println()`. This `printf()` method works the same as the `printf()` from C where the 'f' means format. It takes two parameters, the format and a vararg of arguments to print which can be empty by the way. The formatter itself is implemented in a class called Formatter where you have all the documentation and the syntax you can use. So this Formatter class is the class you need to check for the documentation. You can use a Formatter directly to format a string, or you can use the `String.format()` factory method which creates and calls a formatter for you.

```java
// System.out. is ommitted
printf("%f\n", 0f);
printf("%f\n", 3.14f);
printf("%f\n", 0.314f);
printf("%f\n", 314f);

// > 0.000
// > 3.140
// > 0.314
// > 314.000

// System.out. is ommitted
printf("%+08.3f\n", 0f);
printf("%+08.3f\n", 3.14f);
printf("%+08.3f\n", 0.314f);
printf("%+08.3f\n", 314f);

// > +000.000
// > +003.140
// > +000.314
// > +000.314
```

One last word; you can also format elements with one of the extension of the Format abstract class from java.text which is extended by Message Format, Number Format, Date Format and some others. But that will be for another time.
</details>

## 292. What is a parallel friendly stream source?
<details>
  <summary>Short Answer</summary>

A source of data that is easily splitable.
</details>
<details>
  <summary>Less Short Answer</summary>

A parallel streams splits it source in two chunks again and again until each chunk reaches a certain size where the algorithm decides to process it. For this way of splitting your source to work properly, your source needs to have two properties. First, the parallel streams needs to know how many elements this source will produce. If it's not known, then dividing this source in two parts of the same size is not going to work very well. Then, the size of each chunk also needs to be known for the algorithm to carry on. You may be thinking that if the size of the source is known, then it's also the case when it is split. Well, it's not always the case. For instance, if you split the internal array of a HashSet, you cannot know in advance how many elements you will have in each subarray.

One last word; in a nutshell, the best source is ArrayList. Other in-memory collections like HashSet are not so good and I/O sources are all bad. `Pattern.splitAsStream()` which is a non-collection in-memory structure, is also very bad.
</details>

## 293. What is a Cleaner?
<details>
  <summary>Short Answer</summary>

An API.
</details>
<details>
  <summary>Less Short Answer</summary>

The Cleaner API is some kind of replacement of finalization that fixes the problems this mechanism has. It allows you to execute a task when an object is about to be garbage. This task is usually a lambda. In its simplest form, it's just a Runnable. Of course, if this lambda holds a reference to the object you want to clean, this reference will prevent your object to ever be garbage and your cleaner will never be called. Be careful if you implement a cleaner with an anonymous class because anonymous classes have a sneaky reference on this, which will prevent your object from being garbaged. Your cleaners can be called by different ways, so you need to be careful with race-conditions and the like.

```java
var user = new User();
var cleaner = Cleaner.create()
        .register(user, () -> IO.println("Cleaning")
);
// some more nifty compitations
user = null;

// > Cleaning
```

One last word; The nice thing is that the cleaner cannot revive an object as finalization can. Great.
</details>

## 294. What is operator overloading?
<details>
  <summary>Short Answer</summary>

Something Java has, but not you.
</details>
<details>
  <summary>Less Short Answer</summary>

Operator overloading means that a given operator like plus(+) can operate on different types of operants. For instance, in Java, you can apply plus(+) on numbers and on strings. Plus(+) can add to numbers and can concatenate strings. This is an example of overloading. Technically, adding ints and floats is also overloading. The byte code instruction plus compiles to is not the same and the addition is not the same neither. Adding ints is associative. Adding float or double is not. What you cannot do in Java is define your own overloading. For instance, you can define a Population record and could define the addition of Population objects. That could make sense. But Java does not allow this. You cannot define your own overloading of operators.

```java
String s1 = "Hello";
String s2 = " World";
String concat = s1 + s2; // concat

int i = 1;
int j = 2;
int sum = i + j; // IADD

double d1 = 3.14d;
double d2 = 2.72d;
double d3 = d1 + d2; // DADD
```

One last word; Once Valhalla brings value type to the Java platform, your Population record will become a value record and maybe adding operator overloading for value types could make sense, but that will be for later.
</details>

## 295. How can you stream the content of a directory?
<details>
  <summary>Short Answer</summary>

There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The method is defined on the Files factory class and is called `walk()`. It needs a `Path` where the walking starts and you can give it a depth to avoid exploring super deep hierarchies. And you can even pass an argument to tell if you want to follow symbolic links or not. This algorithm is set to be depth first, meaning that it will explore directories before moving to the next element in a given directory. The result you get is a stream of paths that is lazily evaluated. So if you're looking for a specific element, you can use a `findFirst()` or `findAny() terminal operation and the stream will interrupt their exploration when it is found.

```java
Stream<Path> paths = Files.walk(path, 3);

var javaFiles = paths.filter(p -> p.endsWith(".java")).toList();

var duke = paths.filter(p -> p.startsWith("Duke")).findFirst().orElseThrow();
```

One last word; don't even think about going parallel on such streams. Yours can produce an unknown number of elements, so it will not work very well.
</details>

## 296. How can you map a file to memory?
<details>
  <summary>Short Answer</summary>

There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually 2 patterns. In both cases, you start by creating a File Channel, by providing a Path and some Open Options. Then you have 2 very similar patterns. The first one consists in calling `map()` passing another option, a position in the file you want to map and the size of the region to be mapped. This is the old-fashioned call that returns a `ByteBuffer`. The second pattern consists in passing another argument, which is an Arena. Then what you get is a Memory Segment and this pattern is much better than the first one for many reasons. Closing your arena, usually in a try-with-resources statement, invalidates your Memory Segment and flushes your modifications to the disk if needed.

```java
try(var channel = FileChannel.open(path, StandardOpenOption.READ)){
    var byteBuffer = channel.map(FileChannel.MapMode.READ_ONLY, 0L, size);
}
```

```java
try(
    var arena = Arena.ofConfined(),
    var channel = FileChannel.open(path, StandardOpenOption.READ)
){
    var memorySegment = channel.map(FileChannel.MapMode.READ_ONLY, 0L, size, arena);
}
```
One last word; be careful, because closing your File Channel does not invalidate your Byte Buffer and if you continue writing data to it, this data may still be returned to the disk. Probably not what you would expect.
</details>

## 297. How can you check if a character is a letter?
<details>
  <summary>Short Answer</summary>

There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

For all these kind of things, you need to check the factory methods of the Character class. There are about 50 of them to check many things about your characters. But you still need to be careful, because a character the one that you write, may actually be encoded in two Java chars, that is 32 bits and not 16. So if your application needs to deal with non-trivial characters the answer to this question may be much more complex than what it seems.

```java
var s = "Hello World!";
var isLetter = Character.isLetter(s.charAt(2));
IO.println(isLetter);
var isDigit = Character.isDigit(s.charAt(2));
IO.println(isDigit);
// > true
// > false
```

```java
var flag = """
        \uD83C\uDFF3\uFE0F
        \u200D\uD83C\uDF08""";
IO.println(flag);
IO.println("L = " + flag.length());
// > 🏳️‍🌈
// > L = 6
``` 

One last word; it has also an impact on the value returned by the `length()` method of the String class. `length()` returns the number of Unicode units, so it may actually be larger than what is printed on your screen.
</details>

## 298. Are static members inherited?
<details>
  <summary>Short Answer</summary>

No. But yes.
</details>
<details>
  <summary>Less Short Answer</summary>

This one is actually a trick question. Inheritance is defined on instances and not for static members, so the answer is no. But there is a trick in Java which is the following. If you have a B class that extends a class A, and A defines a public static field or a public static method, then you can get a reference on these through B. In this example, you can write B A and the compiler will be happy. But if the class B defines its own public static method A, then this method will hide the method A defined on the class A.

```java
class A {
    static long a = 314L;
}

class B extends A {
}

var l = B.a;
IO.println("l = " + l);
// > l = 314
``` 

```java
class A {
    static long a = 314L;
}

class B extends A {
    static long a = 272L;
}

var l = B.a;
IO.println("l = " + l);
// > l = 272
``` 

One last word; this is confusing, but it is not inheritance or overriding. Inheritance is for instances only, not static members. Calling an instance method that can be overridden is a virtual call that is resolved at runtime. This static code is resolved at compile time.
</details>

## 299. What is a cache miss?
<details>
  <summary>Short Answer</summary>

Something you want to avoid.
</details>
<details>
  <summary>Less Short Answer</summary>

A cache miss has to do with how CPU are working. All the data you are processing lives in the memory of your machine. Accessing this memory is slow, so your data is first moved to the different levels of caches you have on your CPU, so that it can be accessed quickly. This transfer operates on chunks of memories, in the hope that more than one piece of the data you need is transferred in one go. Think about an array for instance, a single chunk may hold like 8 elements of it that are transferred in one go. For your application, that's a win. If at some point your CPU checks its cache and sees that the data it needs is not there, then it needs to go back to the main memory to get it. This is what a cache miss is. As this round trip is costly, your CPU may decide to switch to another computation and remove yours from the CPU until the data is there and that may be a significant performance hit.

One last word. This is why you should always favor array based in-memory structures or collections over reference-based structures because cache misses can really kill your performance.
</details>

## 300. Special Episode

## 300. What is a distinct stream?
<details>
  <summary>Short Answer</summary>

A stream where all the elements are distinct.
</details>
<details>
  <summary>Less Short Answer</summary>

Distinct is actually one of these characteristics that are defined in the spliterator of your stream and that you can check. A stream created on a Set for instance has this characteristic Set. It means that if you call `distinct()` on it, nothing is done, all the elements are passed directly to the downstream. If it is created on an ArrayList, then calling `distinct()` will store them in a HashSet before pushing them, or not, to the downstream. Since calling `distinct()` returns a Distinct stream, calling `distinct()` again will not trigger any computation, which is what you want.

```java
var ints = List.of(1,2,3,4);
var isDistinct = ints.stream()
        .spliterator()
        .hasCharacteristics(Spliterator.DISTINCT);
IO.println("distinct = " + isDistinct);
// > distinct = false
``` 
```java
var ints = Set.of(1,2,3,4);
var isDistinct = ints.stream()
        .spliterator()
        .hasCharacteristics(Spliterator.DISTINCT);
IO.println("distinct = " + isDistinct);
// > distinct = true
``` 

One last word; Unfortunately, you cannot check these characteristics from the lambdas you pass to the intermediate or terminal method of your stream. And yes, that includes Gatherers and Collectors.
</details>

## 301. What is dependency injection?
<details>
  <summary>Short Answer</summary>

A mechanism to inject dependencies into an object.
</details>
<details>
  <summary>Less Short Answer</summary>

Especially in large applications, the initialization of some objects can be really complex with complex dependency graphs like object A needs object B to work that needs object B1 and B2, etc. And this initialization requires to be made in a precise order to work properly. To organize this initialization, your best bet is for each object to declare what it needs to work and let some external elements to initialize everything. It could be some third-party framework or some internal tool that you've developed yourself. In simple cases, it could even be a simple `main()` method. The easiest and safest way to declare that an object A needs object A1, A2, and A3 to work is to create a constructor in A that takes an instance of A1, A2, and A3. By using reflection, a third-party framework can discover that and do the wiring of all your objects for you. This is called constructor injection and this is the way you should favor.

```java
class A {
    private B b;
}
class B {
    private B1 b1;
    private B2 b2;
}
``` 

```java
class A {
    private A1 a1;
    private A2 a2;
    private A3 a3;
    public A(A1 a1, A2 a2, A3 a3) {
        // initialization
    }
}
``` 

One last word; the type of your dependencies should always be interfaces. It allows you to easily create dummy implementations and you can even use frameworks for that.
</details>

## 302. What is an object monitor?
<details>
  <summary>Short Answer</summary>

Something that has to do with synchronization.
</details>
<details>
  <summary>Less Short Answer</summary>

Objects have been designed in Java so that each of them can act as a monitor for synchronization. You can use any object, even just a simple `new Object()`, to synchronize the block of code. This is due to the fact that every object carries a monitor which is stored in the header of any instance of Object. To be able to enter this block of code, a thread needs to hold this monitor. So when a thread enters a synchronized block, it takes this monitor and gives it back when it exits the block. Then if another thread tries to enter the same block at the same time, it will discover that the monitor is absent, so it will have to wait until it is available again.

```java
Object key = new Object();
public void someMethod() {
    synchronized(key) {
        // your sync code
    }
}
``` 

One last word; having a monitor for each object has 2 consequences. First, it consumes memory. Even if it is not much, it is still an overhead. And second, it prevents some optimizations, like inlining or flattening of objects. Reason why Value Types will not have any monitor, but that will be for another.
time.
</details>

## 303. What is the Epoch?
<details>
  <summary>Short Answer</summary>

A special date in Operating Systems and API.
</details>
<details>
  <summary>Less Short Answer</summary>

Measuring time is actually harder than it seems, especially when all you have are 16-bits integers. So at some point, when the first operating systems were created, people decided that the time would be measured in seconds, starting on January 1st, 1970. It could be different from one OS to the other. So this definition may vary. Of course, this used to have limitations and could generate bugs, especially if you were working with a language which would define an epoch different than the one in your operating system. But now things have been sorted out, well, mostly.

```java
var epocInstant = Instant.EPOCH;
IO.println(epocInstant);
// > 1970-01-01T00:00:00Z

var localDateEpoch = LocalDate.EPOCH;
IO.println(localDateEpoch);
// > 1970-01-01
``` 

One last word; If you need it in your application, you have 2 constants in the Java API to model this epoch, `LocalDate.EPOCH` and `Instant.EPOCH`.
</details>

## 304. How is switch on String working?
<details>
  <summary>Short Answer</summary>

Switching on String actually switches on integer.
</details>
<details>
  <summary>Less Short Answer</summary>

The possibility to switch on string was added in the JDK 7 in 2011, and it uses a trick. It actually computes the hash code of your selector variable, along with the hash codes of your case labels and switches on these integers. And the `hashCode()` method that is used is the one of the String class, which has an unfortunate consequence. It carves in marble the `hashCode()` method of the String class. Changing it would require to recompile all the existing Java code, since the output of this method is hardcoded in the bytecode of your switch statements on Strings. Too bad.

```java
void switchOnString(String s) {
    switch(s) {
        case "one": // do something
        case "two": // do something
        case "three": // do something
    }
}

invokeVirtual // String.hashCode
    lookupSwitch {
        110182: // hash code of one
        115276: // hash code of two
        110339486: // hash code of three
        default:
    }
}
``` 

One last word; You can now switch on types. This is one of the cornerstones of data-oriented programming, and switching on primitive types may also come in the future, but that will for another time.
</details>

## 305. What is a design pattern?
<details>
  <summary>Short Answer</summary>

A recipe to write clean code.
</details>
<details>
  <summary>Less Short Answer</summary>

It is actually a term that refers to a book published in 1994 called Design Patterns, Elements of Reusable Object Oriented Software. Also called the Gang of Four, due to its four authors. Its influence on programming is still immense, even if some of the proposed implementations are a little dated. The book is written in C++ because it was published before Java was released in 1995. There are 23 design patterns in it, each to solve a particular problem in programming. Some are still very well known, like Iterator, Factory, Singleton or Strategy. Some less used like Memento. The Gang of Four also gives you 2 principles in programming. Favor object composition over class inheritance and program to an interface, not an implementation.

One last word; other authors created more design patterns in other books, but I don't think that any of them could reach the popularity and the influence of the Gang of Four.
</details>

## 306. What are bounded type parameters?
<details>
  <summary>Short Answer</summary>

Some ugly stuff, you never know how it is working.
</details>
<details>
  <summary>Less Short Answer</summary>

You know this bizarre `<? super E>` syntax or `<? extends R>`. Yes, this is what we're talking about. This syntax was added with generics to manage type inheritance. On the one hand, we need it and on the other hand, we never know what to put and end up trying stuff until the compiler is happy. So in a nutshell, `<? super T>` represents all the types that are super types of T. For instance, the method `Collection.forEach()` takes a consumer of `<? super T>`. So that when you write `strings.forEach()`, you can pass `IO.println()` that takes instances of Object which is indeed a super type of the type String.

On the other hand, `stream.map()` takes a Function that returns `<? extends R>` and produces a `Stream<R>`. Meaning that this Function can return any subtype of R so that it can be cast into R. One piece of advice, if you're struggling with all this, you can check the signatures of the method of the Stream interface. There are plenty of examples that will help you understand all that.

```java
interface Collection<T> {
    // accepts any super type of T
    void forEach(Consumer<? super T> action);
}

interface Stream<T> {
    Stream<R> map(
            // accepts any subtype of T
            Function<? super T,
                    // produces any subtype of R
                    ? extends R> mapper);
}
``` 

One last word; this is probably the most tricky part of generics. And if you check the methods of Comparator, you may even come across multiple bounded type parameters. That will be for another time.
</details>

## 307. What is a statement?
<details>
  <summary>Short Answer</summary>

Almost anything is a statement.
</details>
<details>
  <summary>Less Short Answer</summary>

A statement is a generic term that represent a complete unit of execution. An expression can be made a statement if you add the semicolon after it. Assignments, method invocations, incrementations or decrementations, object creations are called expression statements. There are also control flow statement. If-then-else, switch, for, while even, return, all these are control flow statements.

```java
// these are expression statements
var message = "Hello";
var length = message.length();
length++;
var mary = new User("Mary");
``` 

One last word; statements are grouped into blocks that are delimited by curly braces. Such blocks can be used wherever a single statement can be used, and sometimes making a block even for a single statement can make your code more readable.
</details>

## 308. What is a Thread Scheduler?
<details>
  <summary>Short Answer</summary>

An object that schedules threads.
</details>
<details>
  <summary>Less Short Answer</summary>

A thread is a piece of code that is executed independently of other threads. While doing so, it uses some CPU resource. At some point, if there are many threads running at the same time, you need to be able to suspend this thread so that the others get a chance to run. This suspension should happen if this thread is blocked, for instance waiting from some data coming from the disk or the network, or waiting for some monitor that is preventing it from executed a synchronized piece of code. That is the role of the Thread Scheduler making sure that the CPU resource is evenly shared among threads, and that the active threads are indeed using the CPU resource and not waiting on the CPU doing nothing. This capacity of suspending a thread is called preemptiveness. A Thread Scheduler can be preemptive or non-preemptive.

One last word; Virtual Threads are using a specific Virtual Threads Scheduler that is not preemptive. Reason why you should never conduct long running in-memory computations in your Virtual Threads. If you do, you could block your entire voted system.
</details>

## 309. What is a final method?
<details>
  <summary>Short Answer</summary>

A method with the final keyword on its declaration.
</details>
<details>
  <summary>Less Short Answer</summary>

The use of the final keyword there prevents any kind of overriding or hiding from the extending classes. So for static method, it means that you cannot create a static method with the same signature in any extending class, that would hide this method and it is forbidden. So final static method cannot be hidden in any extending class.

```java
class A {
    static final void a() {}
}

class B extends A {
    // compiler error!
    static void a() {}
}
``` 

For instance method, it's the same. It means that this method cannot be overridden in any extending class. So you cannot create a method with the same signature in any extending class. In both cases, it is possible to have a method with the same name and different parameters in the same class or in any extending class.

```java
class A {
    final void a() {}
}

class B extends A {
    // compiler error!
    void a() {}
}
``` 

One last word, by the way, if you have a final static method in a class, A, it also prevents a non-static method with the same name in any standing class. And the reverse is also true. A final instance method in a prevents any static method with the same name in its extending classes.
</details>

## 310. What is a LocalDateTime?
<details>
  <summary>Short Answer</summary>

A class from the Date and Time API.
</details>
<details>
  <summary>Less Short Answer</summary>

The Date and Time API has several classes to represent dates and times. All final and LocalDateTime is one of them. Local means that the date it represents is not bound to any time zone. LocalDateTime carries both a date and a time with a nanosecond precision. There are several factory methods to create instances that takes the year, month and day of the month plus an hour, minute, seconds and even nanosecond. There are 2 methods to bind this date to a time zone, `atOffset()` and `atZone()`, and plenty of others to add temporal amounts like days or hours. LocalDateTime objects are non-modifiable. So all these methods return new objects.

```java
var d = LocalDateTime.of(
        2025,   // year
        Month.SEPTEMBER,    // month
        16, // day of month
        12, // hour
        0,  // minute
        0,  // second
        0   // nanosecond
);
var d2 = d.plusDays(2);
 // > 2025-09-18T12:00
``` 

One last word; all these objects from the Date and Time API are good candidates to become value types when Valhalla makes it as a final feature. As such, they are already annotated with `@ValueBased`, but that will be for another time.
</details>

## 311. When does a switch checks for exhaustiveness?
<details>
  <summary>Short Answer</summary>

Not always.
</details>
<details>
  <summary>Less Short Answer</summary>

This question is actually a little trickier than it seems because the switch changed over time. What does it mean for a switch to check for exhaustiveness? It means that, if for some values of your selector variable, you can traverse your switch block without matching anything, you will get a compiler error. In its initial version, the switch was a statement that did not check for exhaustiveness, and they still don't for backward compatibility reasons. But the switch was refactored in Java 14, and now you can get a compiler error if your switch is not exhaustive. The original switch is a statement. It's labels are non-null constants, and the selector variable can only be a byte, short, char or int, and the corresponding wrapper types, String or enum, and that's it. So no long, boolean, float or double. If you're switching on any other type, or have a case label with null or patterns, then your switch statement is an enhanced switch that checks for exhaustiveness.

```java
// non exhaustive 
switch(i) {
    case 0: IO.println(0); break;
    case 1: IO.println(1); break;
}

enum DayOfWeek {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}
// statement, non exhaustive
switch(dayOfWeek){
    case MONDAY:IO.println(0); break;
    case TUESDAY:IO.println(5); break;
}

// expression with case null needs to be exhaustive!
var result = switch(someString) {
    case null: yield -1;
    case MONDAY: yield 0;
    case SATURDAY: yield 5;
    default: yield 10;
};

// expression needs to be exhaustive!
var result = switch(someString) {
    case MONDAY: yield 0;
    case SATURDAY: yield 5;
    default: yield 10;
};
``` 

One last word; a guarded pattern is never part of the set of case labels that contribute to exhaustiveness. Unless it is guarded by true, which is a corner case taken care of by the specification.
</details>

## 312. What is wrong with ThreadLocal variables?
<details>
  <summary>Short Answer</summary>

Almost everything.
</details>
<details>
  <summary>Less Short Answer</summary>

ThreadLocal is a class from Java 2 1998. It was a time where there was no Executor Service, which is a feature of Java 5 2004, so that's 6 years later and if you carefully check the API, you will see that in Java 5, a `remove()` method was also added to the ThreadLocal class. Because before the Executor Service pattern, you would create a thread on demand and let it die and so it's ThreadLocal variables along with it. The Executor Service pattern puts an end to this golden era. Now you reuse your platform threads and you need to take care of the removal of your thread local variables. If you don't, all what you put in them can be reused by any other code that is running in the thread you were previously using. Probably not what you want.

```java
var t1 = new ThreadLocal<String>();
t1.set("Secret Key");

var secretKey = t1.get();

// Don't forget to protect your secrets!
t1.remove();
``` 

One last word; ThreadLocal variables are fully supported by virtual threads. But starting with Java 25, you can use `Scoped Values` instead. They work much better. They can be optimized by the JVM, and you don't need to remove them.
</details>

## 313. What is a guarded pattern?
<details>
  <summary>Short Answer</summary>

A pattern with a guard.
</details>
<details>
  <summary>Less Short Answer</summary>

A guarded pattern is something you can use in a case label. Such a label starts with a type pattern or a record pattern and is followed by your check on the type variables that you created. For instance, you can create a case where you only select circles that are blue and another one for the circles that are green. And a last one for all the other circles. Two elements you need to be aware of. First, a case label with a guarded pattern never counts when it comes to see if your switch is exhaustive or not. And second, a guarded pattern can never dominate any other pattern. So most of the time you will need a case where you check the type or the record with no guard for your switch to be exhaustive.

```java
record Circle(int radius, Color color) {}
var result = switch(circle) {
    case Circle(int _, Color c) when c == Color.BLUE -> 1;
    case Circle(int _, Color c) when c == Color.WHITE -> 1;
    // for exhaustiveness
    case Circle(int _, Color c) -> -1;
};
``` 

One last word; there is an exception to all this for the guided pattern with true, but please avoid doing that in your code.
</details>

## 314. What does work stealing mean?
<details>
  <summary>Short Answer</summary>

Probably not what you think.
</details>
<details>
  <summary>Less Short Answer</summary>

It is a pattern that is used in a Fork/Joint Pools, where you have several waitlists that can accept tasks. Each waitlist is bound to a special thread that picks tasks from this list. There may come a time where the list is empty and the other lists in the pool are not. In that case, the starving thread can steal a task from another list and this is called work stealing. This pattern is used in parallel streams where the main thread creates the first tasks which are stolen by other threads from the Common Fork/Join Pool. It's also used in virtual threads where a virtual thread that is coming back to the thread it was unmounted from can still be taken by another kernel thread in case the first one is busy.

One last word all this is transparent for you as an application developer. You do not need to take care of anything, which is a good thing because it comes with issues when it comes to race conditions and visibility, that are all taken care of by the API.
</details>

## 315. How can you get a substring from a String?
<details>
  <summary>Short Answer</summary>

There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually 2 overloads of this method. The first one takes only the starting index and gives you all the rest of the String. And the second one gives you the String between a starting index and an end index, excluded. You will get an `IndexOutOfBoundException` if you provide bad indexes.

```java
var line = "Hello World!";
var s1 = line.substring(6);
// > World!
var s2 = line.substring(6,11);
// > World
var s3 = line.substring(6,20);
// > StringIndexOutOfBoundsException
``` 

One last word; there was a time back in the days where the string that was returned would share the same char array as the original string. And this was seen as a memory optimization. First, strings are now built on byte arrays, not char arrays anymore. And second, this was removed a long time ago. Just because if you select just two characters from a very large string that you don't need anymore, keeping this original array was not really a memory optimization.
</details>

## 316. How is the Collectors.toMap() working?
<details>
  <summary>Short Answer</summary>

This Collector is used to build maps from keys and values.
</details>
<details>
  <summary>Less Short Answer</summary>

It takes 2 parameters, both are Functions that take the elements of the stream. The first one is used to build the key and the second one to build the value. If you're sure that no duplicate will be generated from your keys, then you can stop there and each element will generate a key value pair in the final Map. If you think that you may have duplicates, or you're sure you will have, then you can provide the third argument, which is a merging Function. It is called by the implementation with the two values that are bound to the same key and you should return a merged value. And if you don't, you will have an exception.

```java
record User(int primaryKey, String name, int age) {}
var users = List.of(u1, u2, ...);
Map<Integer, User> registry1 = users.stream()
        .collect(Collectors.toMap(
                User::primaryKey,
                Function.identity(),
                (u1, u2) -> u1
        ));
        //.collect(Collectors.groupingBy(User::age));
``` 

One last word; If merging consists in adding the elements to a List, then you may consider using a `Collectors.groupingBy()` instead of `.toMap()`, which can create this List for you.
</details>

## 317. What is an object header?
<details>
  <summary>Short Answer</summary>

A header that the JVM needs to manage your objects in memory.
</details>
<details>
  <summary>Less Short Answer</summary>

Each object in Java has a header that carries information that the JVM needs. The size of this header can be as big as 16 bytes. So something significant for small objects like instance of Integer. Several things are stored in this header. The monitor used for looking takes two bits. Four bits are used by the garbage collector. 31 bits for the identity hash code and 32 bits for a pointer to the class of this object. And some of the bits are not used.

One last word; This is a lot of memory and not all of it is actually used. Some objects never get an identity hash code. Most of them are never used for locking. That's the goal of the project `Lilliput`, to compress things and reduce the size of this header. But that will be for another time.
</details>

## 318. What is data alignment?
<details>
  <summary>Short Answer</summary>

Something that has to do with storing elements at specific addresses in memory to read them efficiently.
</details>
<details>
  <summary>Less Short Answer</summary>

Most CPU require your data to be aligned in a specific way in memory. Your shorts,(2 bytes), should be aligned on addresses that are multiples of two. your int,(4 bytes), on addresses that are multiple of 4 and so on. Any short, or int or long that does not comply is set to be not properly aligned or misaligned. It does not mean that you cannot read it anymore of course. It only means that you may need 2 CPU cycles instead of 1 to read it.

0x00FFA000 | byte | byte  | -     | byte
--- |------|-------|-------| -
0x00FFA004 |      |       | short |short
0x00FFA008 |      | int   | int   |int
0x00FFA00C | -    |       |       |
0x00FFA010 |     | short | short |

One last word; it depends on the way your CPU communicates with your memory. A safe approach would be to always align your data properly, but dealing with misaligned data is always possible. This can be configured if you use the Memory API to read this data, but that will be for another time.
</details>

## 319. What is a Reference?
<details>
  <summary>Short Answer</summary>

That one is actually a trick question.
</details>
<details>
  <summary>Less Short Answer</summary>

Every variable in your Java code that is not a primitive type, is a reference variable. A reference is a reference to an object. It is implemented by a pointer which contains an address, but that is not itself an address. If we had a `sizeOf()` method in Java, the `sizeOf()` of any reference variable would be the memory needed to store the object this reference is pointing to. Whereas the `sizeOf()` a pointer would be 4 bytes or 8 bytes, depending on your machine. We do not have pointers in Java, only references. And of course, no possibility to add anything to a pointer as it is a case in C or C++.

```java
// this is a value
int i1 = 0;
// this is a reference
Integer i2 = Integer.valueOf(0);
``` 

```java
// this is a reference
String s1 = "Hello";
// this is a reference
String s2 = "Hello";
// compares references
boolean s = (s1 == s2);
``` 

```java
// this is a reference
int i1 = 1;
// this is a reference
int i2 = 2;
// compares references
boolean s = (i1 == i2);
``` 

One last word; as you know, if you compare 2 reference variables with ==, what you're comparing are the values of these references, not the object that these references are pointing to. So the pointers are still there, just under the surface. This may change with value types and Valhalla. That will be for another time.
</details>

## 320. What is a wrapper class?
<details>
  <summary>Short Answer</summary>

A class that wraps a primitive type.
</details>
<details>
  <summary>Less Short Answer</summary>

6 of them are extensions of the `Number` abstract class; `Byte`, `Short`, `Integer`, `Long` and then `Float` and `Double`. The 2 others are not, and they are `Character` and `Boolean`. They are all very convenient as they carry utility methods, for instance to pass strings of characters or check for some properties of the wrapped value. And they also define constants; `MAX_VALUE` and `MIN_VALUE` for the integer types, `Boolean.TRUE`, `Boolean.FALSE`, and the floating point numbers also have `NaN`, which stands for Not a Number, `POSITIVE_INFINITY`, `NEGATIVE_INFINITY`, and some others. And they also have a type constant that return the class of their primitive type used in a Reflection API.

```java
class Integer {
    public static Integer parseInt(String s){...}
    public static Integer valueOf(int i){...}
    public static final int MAX_VALUE = ...
    public static final int MIN_VALUE = ...
}
```

```java
class Boolean {
    public static final Boolean TRUE = ...
    public static final Boolean FALSE = ...
}
``` 

```java
class Float {
    public static final float NaN = ...
    public static final float POSITIVE_INFINITY = ...
    public static final float NEGATIVE_INFINITY = ...
}
``` 

```java
class Double {
    public static final Class<Double> TYPE = ...
}
``` 

One last word; there is no plan to add any more primitive types to the Java language, but with Valhalla and value types, there will be more wrapper types, like `Float16` for instance, and that is already there as a preview feature.
</details>

## 321. How can you insert a List into another List?
<details>
  <summary>Short Answer</summary>

You can use `subList()` for that.
</details>
<details>
  <summary>Less Short Answer</summary>

`subList()` is a method from the List interface, which gives you a sublist from a list. It takes 2 arguments, a begin index and an end index. And another point is; this sublist is a view on the first List and this view is modifiable. So if you call `addAll()` on this sublist, it will insert the Collection you pass in a main List after the end index. If you're using ArrayList, as you should, you should also favor a single `addAll()` over several `add()` calls as each of them will call a `System.arrayCopy()` on the internal array.

```java
// doesn't work for non-modifiable lists!
var ints = new ArrayList<>(List.of(1, 2, 3));
ints.subList(1, 1)
    .addAll(List.of(0, 0));
// > [1, 0, 0, 2, 3]
``` 

```java
// doesn't work for non-modifiable lists!
var ints = new ArrayList<>(List.of(1, 2, 3, 4, 5));
ints.subList(2, 4)
    .clear()
// > 1, 2, 5
``` 

One last word; this pattern also works with `clear()` that can deletate a range of elements in a List. Neat.
</details>

## 322. What is polymorphism?
<details>
  <summary>Short Answer</summary>

One of the principles of object-oriented programming.
</details>
<details>
  <summary>Less Short Answer</summary>

Inheritance makes it so that when you call an instance method on an object, the real method that your program is going to use can only be known at runtime and not at compile time. Why? Because at runtime, you can pass an extension of the class that is declared in your code that overrides the method you are calling and that is not known by the compiler. This overriding method is the one that should be called. So the method that is executed when you run your application can only be resolved at runtime. This is obvious when you think about interfaces because there you may not have any implementation but it's also the case for regular classes.

```java
void display(Object o) {
    // at compile time the Object.toString() method is called
    IO.println(o.toString());
}
display(new String("Hello"));
// at runtime String.toString() is called
// > Hello

display(new User("Maria", 27));
// at runtime User.toString() is called
// > User[name=Maria, age=27]
``` 

One last word; overriding is only defined for instance method. The static method can also hide another static method but it is a different mechanism that is resolved at compile time.
</details>

## 323. What is a module?
<details>
  <summary>Short Answer</summary>

A notion that is very useful and that you probably don't use.
</details>
<details>
  <summary>Less Short Answer</summary>

Modules were added in Java 9 in 2016. A module is a set of classes and other things that can live in a jar once compiled and that has a descriptor in the form of a `module-info.java` file. This descriptor defines several things like the modules this module depends on and which classes this module exposes to the outside world. This point is very interesting because it adds a level of protections for your classes. You can choose the ones you need to make public and the one you prefer to keep private. So if you're a framework developer, you can change them without breaking your users' application as they just can't see these classes which is super convenient.

```java
// in module-info.java
module java.base {
    exports java.io;
    // and many others!
}
``` 

```java
// in module-info.java
module jdk.zipfs {
    // requires java.base is implict
    provides java.nio.file.spi.FileSystemProvider with jdk.nio.zipfs.ZipFileSystemProvider;
}
``` 

One last word, the nice thing with this system is that it's completely optional to use it. You can stick to the classical classpath and continue writing your application as if it was not there. Backward compatibility is preserved as it should be.
</details>

## 324. What is a ServiceLoader?
<details>
  <summary>Short Answer</summary>

A service that can tell you what implementation was loaded for any given interface.
</details>
<details>
  <summary>Less Short Answer</summary>

If you build a JAR with an interface implementation like JDBC driver for instance, you can add a declaration in this JAR telling that you're providing this implementation. This declaration is a simple text file that sits in the `META-INF` directory of your JAR file. Its name is the full name of the interface you implement and its content is the name of the class that implements that interface. Note that you can put several class names if you have more than one. Then you can use this `ServiceLoader.load()` factory method and pass it the interface you want. It returns a ServiceLoader object that can give you an iterator or a Stream to find the implementations you're looking for.

```java
// in META-INF/services file java.sql.Driver
com.mysql.cj.jdbc.Driver

var loader = ServiceLoader.load(java.sql.Driver.class);
loader
    .stream()
    .map(ServiceLoader.Provider::get)
    .map(Driver::getClass)
    .forEach(IO::println)
// > class com.mysql.cj.jdbc.Driver
``` 

One last word, this mechanism was added in Java 6. That was a long time ago. So you can check the JARs as examples to see how this ServiceLoader is working.
</details>

## 325. What are the different kind of Arenas?
<details>
  <summary>Short Answer</summary>

There are 4 of them.
</details>
<details>
  <summary>Less Short Answer</summary>

An arena is the object from which you can create `Memory Segments` in a Memory API. You can construct 4 types of Arenas with the 4 factory methods on the Arena interface. They are the Global, the Auto, the Confined, and the Shared arenas. The Global arena shares the life cycle of your application. The Auto arena can be garbage collected, but as for the global arena, calling `close()` on it throws an exception. The Confined and the Shared arenas can be closed by calling `close()` on them, which closes the Memory Segments you created with them. And from all these 4 Arenas, the Confined Arena is the only one that cannot be shared among different threads, meaning that the Memory Segments you created from it can only be used in the thread that created this arena.

| Arena        | Bounded lifetime | Closed by the user | Shared among threads |
|--------------|------------------|--------------------|----------------------|
| ofGlobal()   | no               | no                 | yes                  |
| ofAuto()     | no (GC)          | no                 | yes                  |
| ofShared()   | yes              | yes                | yes                  |
| ofConfined() | yes              | yes                | no                   |


One last word, if you're just exploring the API and write some code you will throw away after that, you can safely use the Auto or the Global Arena. But for your application, you should favor the Confined Arena, which is the easiest one to close, or the Shared Arena if you need the multi-thread access. But in that case, closing it will take longer.
</details>

## 326. How can you format a date?
<details>
  <summary>Short Answer</summary>

There are pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There is a `SimpleDateFormat` in `java.text` that extends a Format, which is the legacy way of formatting dates. This is the class that carries the JavaDoc for these Date and Time patterns based on the use of `y`, `M`, `d` and other letters that you never know how it is working. And be careful because this class carries a mutable state. So trying to put an instance of it as a constant in a class so that you can reuse it is a mistake that will give you race conditions. The Date and Time API from Java 8 has its own class to format and parse dates and times called `DateTimeFormatter`. It is non-modifiable so it can be safely shared between threads.

```java
var java26 = new Date(1773619200000L);
var format = new SimpleDateFormat("MM/dd/yyyy");
var formatted = format.format(java26);
// > 03/16/2026
``` 

```java
var java26 = LocalDate.of(2026, Month.MARCH, 16);
//var format = DateTimeFormatter.ofPattern("MM/dd/yyyy");
var format = DateTimeFormatter.ISO_DATE;
var formatted = format.format(java26);
// > 03/16/2026
``` 

One last word, it also uses this horrible Y, M, d, and other letters based formats, but also provides a bunch of standard formats that follow the ISO recommendations.
</details>

## 327. How is the Collectors.mapping() working?
<details>
  <summary>Short Answer</summary>

This is a factory method from the Collectors factory class that creates a Collector that can do a mapping and that needs to push the result to another Collector.
</details>
<details>
  <summary>Less Short Answer</summary>

A mapping is an intermediate operation of the Stream API and a Collector is used in a terminal operation. So this factory method needs a downstream collector which will receive the result of the mapping of the elements pushed by the upstream. Of course, this downstream collector can itself be a composition of more collectors. You need to be careful there because composing too many collectors may lead to some code that is hard to read and hard to understand.

```java
var strings = List.of("1", "2", "3");
var ints = strings.stream()
        .collect(Collectors.mapping(Integer::parseInt, Collectors.toList()));
// > [1, 2, 3]
``` 

```java
var users = List.of(maria, john, susan, mark);
var namesByAge = users.stream()
        .collect(Collectors.groupingBy(User::age, Collectors.mapping(User::getName, Collectors.toList())));
// > 22 -> [Maria]
//   24 -> [John, Susan]
//   23 -> [Mark]
``` 

One last word, Collector composition is a very powerful feature of the Stream API. You can use it when you build maps with `groupingBy() for instance to create the exact histogram you need to analyze your data.
</details>

## 328. How can you get the content of a directory?
<details>
  <summary>Short Answer</summary>

There are several patterns for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There is a legacy pattern available on the File class. It consists in several methods, `list()` or `listFiles()` that return arrays of Strings that are file names or arrays of files. You can also give a FileNameFilter object that can be a lambda by the way, which will filter the elements of your directory before adding them to the result. But if you need to visit sub-directories, you need to do that by hand. The preferred patterns are on the Files factory class. The `walkFileTree()` method takes a `FileVisitor` as a parameter that is called for every element visited and that can visit sub-directories. And a `walk()` method returns a `Stream<Path>` that contains all the elements of these directories and which can also visit sub-directories.

```java
// Legacy, avoid if you can
var currentDir = new File(".");
String[] fileNames = currentDir.list();
File[] javaFiles = currentDir.list((dir, name) -> name.endsWith(".java"));;
``` 

```java
// prefer this pattern
var currentDir = Path.of(".");
var maxDepth = 3;
Stream<Path> paths = Files.walk(currentDir, maxDepth);
var javaFiles = paths
        .filter(Files::isRegularFile)
        .filter(p -> p.toString().endsWith(".java"))
        .toList();
``` 

One last word, you should always prefer the patterns from the Files class. They are based on the use of the Path variable that support different file systems, among other things. The File class is mostly a wrapper on a String of characters with less possibilities than the Path interface.
</details>

## 329. What is the difference between a value and an object?
<details>
  <summary>Short Answer</summary>

A value is a value whereas an object is an object.
</details>
<details>
  <summary>Less Short Answer</summary>

A value is something that is inherently unmodifiable and as a consequence can be defined by a name that fully qualifies it. For instance, 1 is a value. Its name qualifies it. And by the way, this name is not related to any programming language. And trying to modify one doesn't make any sense. If you assign this value to a variable, then you can change the value of this variable to 2, for instance. It changes the value of your variable, but neither 1 nor 2. A value can safely be flattened and inlined where you use it. Whereas an object is something that can carry a state and this state can be defined by a set of possible values and can be modifiable. In that case, if your code needs to check these states, it needs to read a specific piece of memory. No inlining, no flattening, no scalarization. An object can also have a behavior in the form of methods as well as a value. By the way, in Java, primitives do not have behavior, but wrapper types do.

One last word, if an object cannot be modified, then it may define a value that can be inlined, scalarized, or flattened. And this is exactly what Valhalla is doing.
</details>

## 330. How is flatMap() working?
<details>
  <summary>Short Answer</summary>

Very well, but you can do better.
</details>
<details>
  <summary>Less Short Answer</summary>

Flat-map is an intermediate method from the Stream interface. It works like a mapping, except that the mapping Function needs to return a Stream instead of any object. So each element of the upstream is mapped to its own stream by the flat-mapping Function, and then all these streams are flattened in the resulting Stream. Flat-map can be used to concatenate streams and is actually more efficient than `Stream.concat() that you should use with caution.

```java
var countries = List.of(france, germany, spain);
var cities = countries.stream()
        .flatMap(
            // creates a stream for each country
            country -> country.cities().stream()
        )
        .toList();
```

```java
var countries = List.of(france, germany, spain);
var cities = countries.stream()
        .<City>mapMulti(
            // no stream creation, downstream is a Consumer
            (country, downstream) -> country.cities().forEach(downstream)
        )
        .toList();
``` 

One last word; you can also implement the flat-mapping feature with the `mapMulti() method. In that case, you do not create any intermediate streams, the one that are flattened. And in some cases, it can be more efficient to use this method.
</details>

## 331. What is a Memory Layout?
<details>
  <summary>Short Answer</summary>

An API from the Memory API.
</details>
<details>
  <summary>Less Short Answer</summary>

A Memory Layout is an API that allows you to describe how your data is organized in a file for instance, or in the off-heap memory of your application. Think about the structs you have in C for instance, where you state that a Color is made of 4 components Cyan, Magenta, Yellow and Black. And a Pixel is made of 2 coordinates and a Color. Well, the Memory Layout API gives you the elements you need so that you can describe this kind of thing in Java. You can create these Memory Layouts by hand or use a tool for that that is called `Jextract`. Jextract can analyze `.h` file that contains a C struct and generate the corresponding Memory Layout objects for you. Plus it will generate the `VarHandle` that you need to read and write these struck-like elements in your memory.

```c
struct Color {
    int cyan;
    int magenta;
    int yellow;
    int black;
}
struct Pixel {
    int x;
    int y;
    Color color;
}
``` 

```java
MemoryLayout COLOR_LAYOUT = MemoryLayout.structLayout(
        ValueLayout.JAVA_INT.withName("cyan"),
        ValueLayout.JAVA_INT.withName("magenta"),
        ValueLayout.JAVA_INT.withName("yellow"),
        ValueLayout.JAVA_INT.withName("black")
    ).withName("color");

MemoryLayout PIXEL_LAYOUT = MemoryLayout.structLayout(
        COLOR_LAYOUT.withName("color"),
        ValueLayout.JAVA_INT.withName("x"),
        ValueLayout.JAVA_INT.withName("y")
    ).withName("color");
``` 

One last word; Once you have these Memory Layout objects, you can use them to create VarHandle precisely to access this data in files or in the off-heap memory of your application. But that would be for another time.
</details>

## 332. How is String hash code calculated?
<details>
  <summary>Short Answer</summary>

It is a polynom where the coefficients are the characters of the String and the degree is the length of the String, and it is computed for the value 31.
</details>
<details>
  <summary>Less Short Answer</summary>

Why 31? Well, because it's a prime number, and because 31 minus 2 is also a prime number which is 29. And I'm not kidding. But don't worry, there is an iterative algorithm to compute that. And if the string is too long, there is even an implementation that leverages the SIMD kernel of your CPU. In a nutshell, this hash code is quite expensive to compute. Fortunately, a string is non-modifiable. So this hashcode is computed once when you first need it and then cached for later use.

```java
class String {
    // mutable!
    int hash = 0;
    // mutable!
    boolean hashIsZero;
    int hashCode() {
        if (hash = 0 && !hashIsZero) {
            // compute hash code and cache it
        }
    }
}
``` 

One last word; unfortunately, this caching makes the string class modifiable because it has 2 fields, hashCode and the flag hashIsZero that are modified if you need this hashcode. So for that, and probably other things, the String class cannot be a value class as it is now.
</details>

## 333. How is the Collectors.partitionningBy() working?
<details>
  <summary>Short Answer</summary>

It partitions your data on a Predicate and puts the result in a Map.
</details>
<details>
  <summary>Less Short Answer</summary>

`Collectors.partitionningBy()` by is a factory method of the Collectors factory class that builds a Map with keys that are Booleans. It is built on a predicate that is evaluated for all the elements that your stream processes and are put in a Map, where the keys are the 2 boolean, true and false. So, once your data is processed, you can call `map.get() and pass false or true to get the 2 partition. This is useful when you need to filter your data, but still need to work with the elements that were rejected by your Predicate.

```java
var string = ...;
// NOT a HashMap!!!
var map = strings.stream()
        .collect(Collectors.partitioningBy(s -> s.length() % 2 == 0));
var oddLengthes = map.get(false);
var evenLengthes = map.get(true);
``` 

One last word; there is no overload of this method that would take a Map Supplier to create the instance of the Map you want, as you have on other factories for the Collectors factory class like `groupingBy()` or `toMap()`. for `partitionningBy()` what you get is an implementation specific to implement `Map<Boolean, T>`
</details>

## 334. What is the identity hash code?
<details>
  <summary>Short Answer</summary>

An int, that is the identity of this object.
</details>
<details>
  <summary>Less Short Answer</summary>

The `System.identityHashCode() static method is a native method, meaning that the implementation is not written in Java. It guarantees that for a given object, it will always return the same value, meaning that this value cannot be created from the field of this object, since they can be mutated. The value of this identity hashcode has to do with the address where this object is stored in the heap memory of your application. Which is a little more complicated than it seems, because the garbage collector would probably like to move it around while doing its job.

```java
class System {
    static native int identityHashCode(Object o);
}

class User {
    String name;
}

var mary = new User("mary");
System.identityHashCode(mary);
// > 791452441

mary.name = "Maria";
System.identityHashCode(mary);
// > 791452441
``` 

```java
value record User(String name) {}
var mary = new User("mary");
// throws an Exception
System.identityHashCode(mary);
``` 

One last word; with Valhalla, instances of value classes do not have an identity, so this method will throw an exception in that case.
</details>

## 335. How can you use Stream.peek()?
<details>
  <summary>Short Answer</summary>

with caution!
</details>
<details>
  <summary>Less Short Answer</summary>

Unless you use it to debug your stream processing, stay away from this method. It's event written in the JavaDoc. This method mainly exist to support debugging. It takes a consumer and returns the object processed by this stream without changing them. Unless you do that in your Consumer, but please don't. You have mappers for that. If you're doing side effects in this method and you're in a parallel stream, you're on your own when it comes to synchronizing your data. And if you do that, you will probably lose all the benefits of going parallel.

```java
java.util.stream.Stream<T>

@Contract(pure = true)
Stream<T> peek(Consumer<? super T> action);
// Returns a stream consisting of the elements of this stream, additionally performing the provided action on each element as elements are consumed from the resulting stream.
// API Note: This method exists mainly to support debugging, where you want to see the elements as they flow past a certain point ia pipeline:
var ints = List.of(1, 2, 3);
ints.stream()
    .map(i -> i * i)
    // NOT in production!!!
    .peek(IO::println)
    .toList();
// > 1 4 9
``` 

One last word; stick to the documentation. If you want to understand the objects that are flowing through your stream, this method is useful, but don't use it in a production environment
</details>

## 336. What is a Singleton?
<details>
  <summary>Short Answer</summary>

A pattern from the GoF.
</details>
<details>
  <summary>Less Short Answer</summary>

In a nutshell, the Singleton is implemented by classes that can have only one instance. And implementing singletons correctly is actually not that simple. There are 2 constraints on singletons. First, you want to initialize them lazily, only if they are needed and when they are needed. Why? Because in large applications, you may have many singletons, and if you decide to initialize all of them before your application is available for doing anything, then you may have to wait for some time. And second, you want this initialization to be thread-safe. And if it's not handled correctly, you may end up with several instances instead of one, which could be a problem. So people came with many solutions to implement singletons correctly. But in the end, you need one class per singleton, which is not that great.

One last word; implementing singleton with enumeration is probably as of now, your best bet. Avoid this horrible double-check locking pattern and keep an eye on the lazy constants that are coming to the JDK. That could be the solution you need, but that will be for another time.
</details>

## 337. What is double-check locking?
<details>
  <summary>Short Answer</summary>

Something that looks like a good idea, but that is not that great.
</details>
<details>
  <summary>Less Short Answer</summary>

It is a complex pattern, error prone, and odds are that you don't need it. This pattern was first created to implement the Singleton pattern. It can initialize your Singleton lazily and in a safe way, but the code you need to write for that is just horrible, and performance wise it's not so great. Your field needs to be volatile, meaning that every time you read it, there is a check to make sure that it is not modified by some other thread, which is not supposed to happen.

```java
static class Singleton {
    static volatile Singleton instance;
    
    static Singleton instance() {
        if (instance != null) {
            return instance;
        } else {
            synchronized(Singleton.class) {
                if (instance != null) {
                    instance = new Singleton();
                    return instance;
                }
            }
        }
    }
}
```

One last word; using enumeration was proposed by the excellent book, `Effective Java`, written by Josh Bloch and it is still the simplest way to create singletones in your application, used in a JDK itself. For an example, you can check the `Comparator.naturalOrder()` factory method, for instance.
</details>

## 338. What is the String pool?
<details>
  <summary>Short Answer</summary>

A pool of strings.
</details>
<details>
  <summary>Less Short Answer</summary>

Strings of characters may take a lot of space in your memory and since you cannot change the value of a String of characters during its lifetime, it may be an optimization to try to cache them. You can do so by calling the `intern()` method on the String that returns a string. Calling this method will check if an instance already in a pool has the same value as your String. If it's not the case, then it will add it. And in both cases, it returns the instance that is in a pool. In the end, you may save memory by doing that. No duplication is possible in a pool. Putting all your string in a pool may sound like something you should be doing. Actually, you need to be a little more cautious than that because putting a string in a pool is interesting only if you have many references to it. If it is a specific String that could be garbaged soon, don't put it in a pool.

```java
var string = "Used everywhere";
// may become a different instance
string = string.intern();
```

```java
var string = "Used once or twice";
// don't bother
string = string.intern();
```

One last word; you need to be very cautious when it comes to optimization or possible performance gain. Whatever you do, you need to carefully observe the effects on your application in a production environment.
</details>

## 339. What is the off-heap memory?
<details>
  <summary>Short Answer</summary>

A portion of memory that is not in the heap memory.
</details>
<details>
  <summary>Less Short Answer</summary>

The heap memory is the realm of the garbage collector. The garbage collector can give you pieces of this memory and then when you don't need them anymore, it will take them back. In a nutshell, that's what the garbage collector is doing. The off-heap memory is not managed by the garbage collector. To get pieces of it, you need to use the old `ByteBuffer` API or better the `Memory` API. You can get very large segments in it, that will not be moved around by the garbage collector activity. So it's great to map files in memory, for instance.

```java
var user = new User("Patricia");
var memorySegment = Arena.ofAuto().allocate(1_000_000_000_000L);
```

One last word; the ByteBuffer API is an API from Java 4 that was in 2002 and it can give you access to the off-memory. It was superseded in 22 by the Memory API, which is safer to use and can index the memory segments with longs instead of ints for the ByteBuffer. Much better for 64-bit systems.
</details>

## 340. Why do stateful operations don't play well with parallel streams?
<details>
  <summary>Short Answer</summary>

Because you need to share the state between the multiple threads.
</details>
<details>
  <summary>Less Short Answer</summary>

Some stream operations are said to be stateful. That's the case for `limit()` or `skip()`, for instance. Limit() needs to interrupt your stream after it saw a given amount of elements. And if your stream is ordered, it should return the N first elements of the upstream, not N elements randomly chosen. Even if your stream is not ordered, it still needs an internal counter that is shared among the different threads that are computing your stream in parallel. This added synchronization can only slow down your computation, something you probably want to avoid.

```java
var ints = List.of(/* lots of */);
var result = ints.stream()
        // don't go parallel in that case
        .parallel()
        // the counter is shared among threads.
        .limit(100)
        .toList();
```

One last word; you need to be careful when you use parallel streams. In general, parallel stream will use all the cores of your CPU to conduct their operations and may slow down your other processes. When it comes to performance, as usual, measure, don't guess.
</details>

## 341. How does dropWhile() work?
<details>
  <summary>Short Answer</summary>

It acts like a door that is closed at first and that opens on a Predicate.
</details>
<details>
  <summary>Less Short Answer</summary>

`dropWhile()` is an intermediate method of the Stream API. It takes a Predicate as a parameter that is evaluated for the elements of the streamer. While the predicate results to false, no element is pushed to the downstream. When the predicates resolve to true then the door opens meaning that all the remaining elements are pushed to the downstream, and the Predicate is not evaluated anymore. If your stream is ordered, then dropWhile() drops the first elements of your stream. But if your stream is not ordered, then this notion of first element is not defined, so the results may vary. The implementation can actually drop any subset of your source.

```java
var ints = List.of(1, 5, 3, 0, 2, 6, 8, 3, 2, 5);
ints.stream()
    .dropWhile(n -> n < 6)
    .toList();
// > 6, 8, 3, 2, 5
```

One last word; dropWhile() is a stateful operation, meaning that it does not play well with parallel streams, especially if your stream is ordered. Actually, using dropWhile() on an ordered parallel stream will probably slow down your operation, so it's probably not a good idea.
</details>

## 342. What is String deduplication?
<details>
  <summary>Short Answer</summary>

A feature that may save some memory in your application.
</details>
<details>
  <summary>Less Short Answer</summary>

String deduplication consists in detecting if two Strings of characters have the same value in your application and then create only one instance of their internal arrays. You can share Strings in Java because once you created one, you cannot change its value. This deduplication feature was added to the G1 garbage collector back in the days of Java 8 and the deduplication actually operates on the byte array of the String, not on the String object itself. And because there is some CPU time involved, the deduplication is attempted only on Strings that have a certain age.

```java
var s1 = new String("Hello");
var s2 = new String("Hello");
```

One last word; String deduplication is also supported by ZGC since Java 18. You need to add the option `-XX:UseStringDeduplication` to activate it.
</details>

## 343. What is the difference between a wrapper class and a value-based class?
<details>
  <summary>Short Answer</summary>

They are not the same.
</details>
<details>
  <summary>Less Short Answer</summary>

A wrapper class is a value-based class, but not the contrary. A wrapper class is a class that wraps a primitive type and they have been in a JDK since the beginning and that's all there is to it. A value-based class is a notion that is coming from `Valhalla` and that appeared in JDK 16. Technically speaking, it is an annotation added on some classes. The wrapper classes have it, but also some classes from the Date and Time API for instance, or Optional and even some non-modifiable collections are annotated with `@ValueBased`. This annotation triggers some warnings at compile time. If you do things with these classes, that will fail once Valhalla is there, like using their instances for synchronization for instance.

```java
@jdk.internal.ValueBased
class Integer extends Number {
}

Integer key = ...;

// Warning: synchronizing on instance of a value-based class
synchronized (key) {
}
```

```java
@jdk.internal.ValueBased
final class Integer extends Number {}

@jdk.internal.ValueBased
final class Duration {}

@jdk.internal.ValueBased
final class Optional<T> {}

@jdk.internal.ValueBased
// returned by Set.of(...)
final class SetN<E> {}
```

One last word; this annotation is internal to the JDK. You can see it if you check the source code, but you cannot use it for your own classes.
</details>

## 344. How does the Collectors.teeing() work?
<details>
  <summary>Short Answer</summary>

The `teeing()` Collector is a rather complex collector added in JDK 12.
</details>
<details>
  <summary>Less Short Answer</summary>

The `teeing()` collector consists in collecting your stream with two different collectors that will produce two different results and then merging these results with a merging function. These two collectors are the first two parameters of the teeing() method and you need to know your Collector API pretty well to write them. That being said, this collector is very useful when you need to apply two different algorithms on the same stream without going through it twice.

```java
var strings = List.of("1", "2", "three", ...);
// first return the conversion
Function<String, Stream<Integer>> parseIntSuccess = s -> {
    try {
        return Stream.of(Integer.parseInt(s));
    } catch (Exception _) {
        return Stream.empty();
    }
};

// Second return the conversion
Function<String, Stream<Integer>> parseIntFailure = s -> {
    try {
        var _ = Integer.parseInt(s);
        return Stream.empty();
    } catch (Exception e) {
        return Stream.empty(e);
    }
};

// specify the result
record Result(List<Integer> parsingResult, List<Exception> e) {}

// then collect the result
var result = strings.stream()
        .collect(Collectors.teeing(
            flatMapping(parseIntSuccess, toList()),
            flatMapping(parseIntFailure, toList()),
            Result::new
        ));
```

One last word; avoiding the streaming of your data twice is especially useful when your streaming can only be done once, like you're streaming an I/O source for instance. And you need to avoid buffering everything in memory. In that case, the teeing() collector may be extremely useful.
</details>

## 345. How many objects are there in a Stream?
<details>
  <summary>Short Answer</summary>
Zero
</details>
<details>
  <summary>Less Short Answer</summary>

The Stream is a pipeline that pulls objects from a source and pushes them to a downstream or a terminal operation. So the rule is, there is no object in a Stream. That being said, some streams are managing an internal mutable state that may be storing the elements it consumes for processing. That's the case of the `distinct()` operation that stores the element of the stream in a `Set` and the `sorted() operation that needs to store them before sorting them. But a mapping, a filtering, a flat-mapping, all these regular operations do not store any object.

```java
var ints = List.of(1, 2, 3);
ints.stream()   // empty
    .map(n -> n * 2)  // empty
    .filter(n -> n <= 5>)  // empty
    .flatMap(n -> Stream.iterate(0, p -> p < n, p -> p + 1))  // empty
    .distinct()  // buffer!
    .toList()  // no more stream
```

One last word; this feature makes the Stream API very powerful. A Stream can consume a reasonable amount of memory while still being able to process very large amounts of data, much larger than what you could store in the memory of your application.
</details>

## 346. How can you create a pre-filled List?
<details>
  <summary>Short Answer</summary>
There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

You can just call `List.of()` and pass the elements you need in that list. Just be aware that there are restrictions on the implementation you get. First, you cannot have null values in this list. Why would you put null values in a list? And then the list you get is non-modifiable. The implementations you get are specific to these factory methods and optimized in several ways so that the operations on these lists are fast. And by the way, the implementations you get are also Serializable.

```java
var empty = List.of();
var singleton = List.of(1);
// NullPointerException
var nope = List.of(1, null);
// UnsupportedOperationException
var neither = singleton.add(2);
```

One last word; this `List.of()` factory method was added in JDK9 as part of the Convenience factory methods for Collections feature. So there is an equivalent method for `Set` and even if it's not mentioned in the name of the feature also for `Map`s.
</details>

## 347. What is hashcode collision?
<details>
  <summary>Short Answer</summary>
Something that can happen when two different objects have the same hash code.
</details>
<details>
  <summary>Less Short Answer</summary>

From a technical point of view, a hashcode is an int encoded on 32 bits, and you can have way more different objects than 2^32. So there has to be collisions. By the way, that's the reason why the specification says that `two objects that are equals need to have the same hash code` but the opposite is not true. In fact, it cannot be true. Having hash collisions can have unexpected effects on your application, including bad effects. For instance, if you store your objects in a Set, they are actually added to an internal Map where the keys are the hashcode of these objects. In case of many collisions, calling `contains()`, for instance, may not be an `O(1)` operation anymore, but an `O(log(n))`. Not that bad, but still not as fast.

One last word; one more reason to avoid parallel streams on Set is that if you have too many collisions, your set may not be split properly, and going parallel may hurt your performance instead of improving it.
</details>

## 348. What is dependency inversion?
<details>
  <summary>Short Answer</summary>
Inversion means that the dependency between two modules, for instance, at compile time is the opposite of the dependency at runtime.
</details>
<details>
  <summary>Less Short Answer</summary>

You may be wondering how is this even possible? Well, it's actually very simple and very common too. If you have a module A that uses some classes of a module B, then A depends on B at compile time and also at runtime. If you want to make B depends on A at compile time, then what you need to do is create an interface in A with what A needs from B, and this interface can use records to transport the data from B to A. And then B needs to implement this interface. Now, B depends on A at compile time. This is exactly how the JDBC API works for instance. Most of what it contains are interfaces implemented by drivers that are specific to the database you're using.

```java

```

One last word; the nice thing with this approach is that when you need to update B for whatever reason, there is no need to recompile A. Why? Because A does not even know B. One less pain point in your application.
</details>

## 349. What is the first thing a constructor does?
<details>
  <summary>Short Answer</summary>
It calls another constructor. 
</details>
<details>
  <summary>Less Short Answer</summary>

You can issue this call manually, which is handy if you need to call a specific constructor, either from the same class with `this()` or from the superclass with `super()`. And if you do not write this code yourself, then a call to `super()` is added for you by the compiler. Reason why, if your superclass does not have a no-arg constructor, you need to call one by hand or suffer a compiler error. If you don't write any constructor, then the compiler adds one for you that does not take any argument and that just calls `super()`.

```java
class A extends B {
    A() {
        super(); // too bad
        if (isInvalid) {
            throw new IllegalArgumentException();
        }
    }
}
```

One last word; you cannot prevent the execution of these super constructors, and it can be an overhead if in the end you decide not to create this object because the arguments you get are not valid. Well, until now, because this change in JDK25, you can now call `super()` whenever you want, but that will be for another time.
</details>

## 350. What is the JavaDoc?
<details>
  <summary>Short Answer</summary>
A very handy tool to write and render the documentation of your code because you always write some documentation for your code, don't you? 
</details>
<details>
  <summary>Less Short Answer</summary>

From the beginning, Java thought about documenting all the elements you can write: classes, interfaces, and the like. You can write your JavaDoc in special comments and use special tags to document what the method is doing, what are the parameters it takes and what is their users or what exceptions it may throw. You can add some Java do on classes, methods, fields, but also on packages, using a special file called `package-info.java` very handy. All the JDK JavaDoc is written in that way, and you can check it out, for examples.

```java
/**
 * The root interface in the <i>collection hierarchy</i>. A collection represents a group of objects, known as its <i>elements</i>.
 *
 * @param <E> the types of elements
 *
 * @author Josh Bloch
 * @author Neal Gafter
 */
interface Collection<E> extends Iterable<E> {
    /**
     * Returns {@code true} if this collection contains no elements.
     *
     * @return {@code true} if this collection contains no elements
     */
    boolean isEmpty();
}
```

```java
class ArrayList<E> implements List<E> {
    /**
     * The size of the ArrayList (the number of elements it contains).
     *
     * @serial 
     */
    private int size;
}
```

```java
// in the package-info.java file in the corresponding package

/**
 * This package contains various utility classes for my application.
 */
package com.myapp.util;
```

One last word; back in the days it was written in HTML and it was great because you could read it from a browser. Now you can also write it in Markdown. That's a feature from JDK23, but that will be for another time.
</details>

## 351. How can you run a parallel Stream in a specific pool of threads?
<details>
  <summary>Short Answer</summary>
There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The fact is this pattern is a little hidden. As you know, a parallel stream runs in a `Common Fork/Join Pool` by default. There is only one such pool in your application, and the number of threads is set to the number of virtual cores that you have on your CPU. There may be situations where you need to decrease this number of threads because you want to keep some CPU cycles for other things than running your parallel streams. You can do that with a JVM option called `java.util.concurrent.ForkJoinPool.common.parallelism`. If you set this property to 3, it will create three threads in a Common Fork/Join Pool on your application. So, your parallel streams will work on three threads. But, you can do better. If you run a stream in a thread that is part of a Fork-Join Pool and this stream is a parallel stream, then it will run in this Fork/Join Pool and not the Common Fork/Join Pool. So, the trick is to create a Callable that will carry your parallel stream computation and submit this Callable to a Fork/Join Pool that you created yourself, and that's it.

```bash
# restricts the size of the Common Fork/Join pool to 3
java -Djava.util.concurrent.ForkJoinPool.common.parallelism=3 MyParallelStreamComputation
```

```java
Callable<Map<String, Data>> task = () -> {
    data.parallelStream()
        .map(...)
        .filter(...)
        .collect(...)
};
var forkJoinPool = new ForkJoinPool(3);
forkJoinPool.submit(task);
```

One last word; Is it a good idea? Well, you need to think about it very carefully because having a gazillion Fork/Join Pool in your application hammering your CPU like crazy, is most certainly a very, very bad idea. Does running your stream in parallel bring better performance to your application? When it comes to performance, measure. Don't guess.
</details>

## 352. What is the difference between ByteBuffer and MemorySegment?
<details>
  <summary>Short Answer</summary>
They are not the same.
</details>
<details>
  <summary>Less Short Answer</summary>

ByteBuffer is a class from Java 4 designed in 2002 that gives you access to the off-heap memory of your application. Memory Segment is an interface from Java 22, from 2024, that kind of does the same thing. A ByteBuffer has a 32-bit indexes, where memory segment has 64-bit indexes. You cannot free a ByteBuffer yourself, which may lead to OutOfMemoryExceptions without you being able to do anything about it. A MemorySegment is obtained from an Arena that is auto-closable, so you can free them on demand. You can control how different threads can access your MemorySegment and even prevent any other thread than yours to access them with ByteBuffer, when it comes to concurrency, you're on your own.

```bash
ByteBuffer            MemorySegment
32 bits indexes       64 bits indexes
Freed by the GC       Freed on demand
Open to concurrency   Controlled concurrent access
```

One last word; in case I have not been explicit enough, using ByteBuffer in any place other than legacy code is really not a good idea. Learn how to use Arenas, MemorySegments, and MemoryLayouts. It will be much better for your application. I even have a JEP Cafe on this subject.
</details>

## 353. What is a ScopedValue?
<details>
  <summary>Short Answer</summary>
A value that you can pass around in your application without relying on method arguments.
</details>
<details>
  <summary>Less Short Answer</summary>

Passing elements from one method to another method without using method parameters is something you need when you write callbacks. `ThreadLocal` variables were created exactly for that, to pass elements from one servlet to the other that was in Java 2 in 1998. ThreadLocal variables have several issues; They are mutable, they are bound to a thread. You need to call `remove()` on them when you're done with them, and if you don't, the next task this thread will execute will have access to it, something you want to avoid. ScopeValues are a replacement that is bound to a task namely, a Runnable or a Callable, and not bound to any thread. You don't need to remove them because they are not transmitted to other threads unless created by a structured task scope. So, they cannot escape your method call.

```java
static final ScopedValue KEY_1 = ScopedValue.instance();
static final ScopedValue KEY_2 = ScopedValue.instance();
Runnable task = () -> ...;
// You can create several bindings
// The bindings ca no escape the task
ScopedValue
        .where(KEY_1, "Value 1")
        .where(KEY_1, "Value 2")
        .run(task);
```

One last word; be careful because the API does not give you thread safety. So, if you share a mutable ScopedValue among different threads, then you need to manage the synchronization yourself. Sticking to non-modifiable ScopedValues is probably your best choice.
</details>

## 354. How can you explore a tree of directories?
<details>
  <summary>Short Answer</summary>
There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually two patterns. You can use the method `Files.directoryStream()` that gives you access to all the entries of a directory. You can then filter them with a regular expression, and when you find a directory, recursively explore this directory. Using recursion is always a little dangerous. You can get StackOverflowExceptions, while doing that something you usually want to avoid. So, there is another method, `Files.walkFileTree() that takes a `FileVisitor` as a parameter. It implements a `Visitor` pattern, so you can give a callback for every entry that is found. It visits the content of a directory, and when it finds a subdirectory, you can tell this method to explore this subdirectory or not.

```java
var rootDir = Path.of("");
try(var entries = Files.newDirectoryStream(rootDir)) {
    for (var entry : entries) {
        var isDirectory = Files.isDirectory(entry);
        var isFile = Files.isRegularFile(entry);
    }
}
```

```java
try(Files.walkFileTree(rootDir, new SimpleFileVisitor<>())) {
    FileVisitResult preVisitDirectory(dir, dirAttrs) {}
    FileVisitResult postVisitDirectory(dir, ioException) {}
    FileVisitResult visitFile(file, fileAttributes) {}
    FileVisitResult visitFileFailed(file, ioException) {}
});

enum FileVisitResult{
    CONTINUE,
    TERMINATE,
    SKIP_SUBTREE,
    SKIP_SIBLINGS
}
```
One last word; you need to keep in mind that a file system can be modified while you explore the content of a directory. So, you can come across weird errors, if it takes too long. Competing with other processors accessing your file system, that's another level of concurrency issues.
</details>

## 355. What is an EnumMap?
<details>
  <summary>Short Answer</summary>
A Map.
</details>
<details>
  <summary>Less Short Answer</summary>

An EnumMap is a map where the keys are the values of a single enum that allows for a very efficient implementation both memory-wise and CPU-wise. Since the enumerated values are known before the map is created, and these values have an index, you can simply store the values in an array which size is known upfront. You will never need to resize this array once it has been created. And using this index makes it so that you do not need to compute any hash code.

```java
enum DayOfWeek{
    MON, TUE, WED, THU, FRI, SAT, SUN
}
var map = new EnumMap<DayOfWeek, Data>(DayOfWeek.class);
```
One last word; this map does not support null keys. Why would you put a null key in a map? But it does support null values(come on, seriously?). Trying to add a null key will throw a `NullPointerException, but you can still check for the presence or try to remove a null key and get false as a result.
</details>

## 356. How can you use Markdown in your JavaDoc?
<details>
  <summary>Short Answer</summary>
There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Writing JavaDoc may not be your thing, but it is still a very interesting feature of the Java platform. In 1995, people chose to use HTML for the JavaDoc, and it was probably an excellent choice at the time. And somehow that's still the case, you can easily read your JavaDoc in a browser. But 1995, that was a long time ago, and nowadays writing Markdown is probably easier to do and as efficient. To write some Markdown code in your JavaDoc, all you need to do is to add this triple slash(///) at the beginning of each line. Several Markdown features are supported, including titling and links, which is great.

```java
/**
 * This service takes a String and returns an instance of User corresponding to this index and name.
 *
 * @param index the index of the user
 * @param name the name of the user
 * @return the instance of corresponding user
 */
User service(int index, String name) {
    return new User("Jose");
}
```

```java
/// ## Definition of the Service
/// This service takes a [java.lang.String] and returns an instance of [org.myapp.model.User] corresponding to this index and name.
/// ## How to use the Service
/// ### A first, simple case
/// ### A more complex case
/// @param index the index of the user
/// @param name the name of the user
/// @return the instance of corresponding user
/// 
User service(int index, String name) {
    return new User("Jose");
}
```

One last word; you can also include snippets of code in your JavaDoc, so that the examples you show are tested during the building process of your application. Another great addition to this old feature. But that will be for another time.
</details>

## 357. How should you check if a value is null?
<details>
  <summary>Short Answer</summary>
There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

You can always write a test with equal equal(==) that will work of course, but a better pattern is to call `Objects.requireNonNull()`. It has three advantages. First, this simple factory method throws the `NullPointerException` for you explicitly. Second, it returns the object you pass, so you can inline this null check with the use of the variable you want to check. And third, it can take a custom error message if you want to give context or information to debug the problem.

```java
boolean isEmpty(String value) {
    return value.isEmpty();
}
```

```java
boolean isEmpty(String value) {
    return Objects.requireNonNull(value).isEmpty();
}
```

```java
boolean isEmpty(String value) {
    return Objects.requireNonNull(value, "You gave me a null value").isEmpty();
}
```

```java
boolean isEmpty(String value) {
    return Objects.requireNonNull(value, () -> "You gave me a null value").isEmpty();
}
```

```java
boolean isEmpty(String value) {
    return Objects.requireNonNullElse(value, "Default value").isEmpty();
}
```

```java
boolean isEmpty(String value) {
    return Objects.requireNonNullElse(value, () -> "Default value").isEmpty();
}
```

One last word; there is also an overload of this method that can return a default value instead of throwing the `NullPointerException`. You can pass this value as an argument, or if it's expensive to create, pass a Supplier to build it. Neat.
</details>

## 358. Is Collections.unmodifiableList() non-modifiable?
<details>
  <summary>Short Answer</summary>
That's a trick question. 
</details>
<details>
  <summary>Less Short Answer</summary>

The answer should be an obvious yes, and in a way it is. `Collections.unmodifiableList()` returns a list that you cannot modify, calling `add()`, `remove()`, `clear()`, and all these kind of methods will throw an `UnsupportedOperationException`. But this non-modifiable list is actually a wrapper on the list you pass as an argument. No defensive copy is made. So, if you keep a reference to this list and modify it, you will see these modifications in the unmodifiable list.

```java
var ints = Arrays.asList(1, 2, 3, 4, 5);
var unmodifiableInts = Collections.unmodifiableList(ints);
IO.println(unmodifiableInts);
// > [1, 2, 3, 4, 5]

// UnsupportedOperationException
unmodifiableInts.set(1, 20);

ints.set(1, 20);
// > [1, 20, 3, 4, 5]
```

One last word; whatever you do, if you need an unmodifiable list built from a regular list, you need to make a defensive copy. `Collections.unmodifiableList()` is a very good first choice, but you can also use one of the `List.of()` patterns.
</details>

## 359. How can you use regular expressions?
<details>
  <summary>Short Answer</summary>
There are several classes for that.
</details>
<details>
  <summary>Less Short Answer</summary>

All these classes are in the `java.util.regex` package. First, you need to create a `Pattern` with the Pattern class using the `of()` factory method. You can use this pattern to split the text lazily with the `splitAsStream()` method, passing this text as an argument. What you get is a stream that you can analyze with the traditional stream patterns. Second, you can also call `matcher()` and pass your text to match against this pattern. What you get is a `Matcher` object. You can then call `matcher.find()` and then `matcher.group()` to jump from one matching subsequence to the other. Calling `matcher.start()` and `matcher.end()` gives you the position of this subsequence in the text. And you can also call `replace()` on this matcher to replace the matching subsequences with what you need.

```java
var pattern = Pattern.of("[a-z]");
// someText is split lazily
Stream<String> stream = pattern.splitAsStream(someText);
```
```java
var pattern = Pattern.of("[a-z]");
var matcher = pattern.matcher(someText);
while (matcher.find()) {
    var element = matcher.group();
    var startIndex = matcher.start();
    var endIndex = matcher.end();
}
var replaced = matcher.replace(replacement);
```

One last word; the regular expression engine also supports groups and named groups with method to explore them directly. But that will be for another time.
</details>

## 360. How can you gather statistics on a Stream?
<details>
  <summary>Short Answer</summary>
There is a Collector for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually three, depending on the type of the statistics you need. You can get them with the `summarizing()` factory methods from the `Collectors` class. There is one for integers, one for longs, and one for doubles. So, `summarizingDouble` is for double. There return is summary statistics object, one for each type, that computes the `count()`, the `sum()`, the `min()`, the `max()`, and the `average()` in one pass over your data.

```java
var stream = ...;
DoubleSummaryStatistics stats = stream.collect(Collectors.summarizingDouble(someToDoubleFunction));
long count = stats.getCount();
long sum = stats.getSum();
long min = stats.getMin();
long max = stats.getMax();
double average = stats.getAverage();
```

One last word, these summary statistics objects are in fact Consumers, and all the statistics are computed in the `accept()` method of these Consumers. So, if you need other statistics than these, copying this pattern is very easy. You just need to create your own Summary Statistics object, and copy the pattern from one of the factory methods. And it even supports parallelism.
</details>

## 361. Should you comment your code?
<details>
  <summary>Short Answer</summary>
No.
</details>
<details>
  <summary>Less Short Answer</summary>

If you need comments to explain your code, it means that it is not readable enough. So, instead of writing comments, you should work on the readability of your code. That should be your first reflex and it's much harder to do. Comments are not documentation. Documentation is written using the Javadoc and Javadoc is of paramount importance. It should be precise, accurate, it should give you example on how to use your code and explain what is happening if something goes wrong. Your Javadoc should be proofread during your code reviews to make sure it has the right level of quality. Comments, on the other hand, live their own life and your code also lives its own life, but both are not always related. Sometimes comments are just useless and sometimes you fix bugs in your code or change what it's doing, leaving the comments as they are. And at some point, what the comments tell you about your code is no longer related to what your code is actually doing. So, no one reads them anymore and they just stay there rotting, polluting your code base.

```java
class User {
    String firstName;
    String firstName() {
        // returns the name
        if (this.firstName != null) {
            return this.firstName;
        } else {
            return "";
        }
    }
}
```

One last word; there are exceptions to this rule. For instance, when you need to give some detail on a complex algorithm, your code implements. You can check the `ConcurrentHashMap` or the `ConcurrentSkipListMap` classes, for instance.
</details>

## 362. How can you know what thread is running your code?
<details>
  <summary>Short Answer</summary>
There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The method you need to call is a factory method from the `Thread` class called `currentThread()`. It gives you a reference on the thread that is running your code. There are several cases where you need to call this method apart from debugging or analyzing purposes. If you execute a long-running task and you need to manage the interruption of this task yourself, then you need to monitor the interrupted status of the thread that is executing your task. You can do that by calling `Thread.currentThread().isInterrupted()`. If this method returns true, then you need to stop your task.

```java
class Main {
    void main() {
        var currentThread = Thread.currentThread();
    }
}
// For a platform thread
// > Thread[#3,main,5,main]

// For a virtual thread
// > VirtualThread[#42]/runnable@ForkJoinPool-1-worker-1
```

One last word; `Thread.currentThread()` returns the platform thread or the virtual thread that is running your task. And in that case, you don't have access to the underlying platform thread.
</details>

## 363. How can you generate the JavaDoc?
<details>
  <summary>Short Answer</summary>
There is a tool for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The Javadoc tool is a tool that you have in the standard JDK distribution and that you can use even if most of the time your IDE uses it for you. Javadoc can analyze all your class files and will take the so-called Javadoc comments to generate a set of HTML pages that you can distribute along with your application. As all the tools available in the JDK, Javadoc is also available as a service that you can use programmatically. You need to check the `ToolProvider` interface for more detail. To invoke this tool, just type `javadoc` then give it some option. The trick is the Javadoc tool works with your source files and not your class files because it needs to read them for comments. Then it generates a lot, I mean really a lot! of HTML files and JavaScript files that contains the documentation of your application.

```java
record User(String name, int age) {}
// > javadoc java/dev/User.java
// Generating java/dev/User.html...
// Generating java/dev/package-summary.html...
// Generating java/dev/package-tree.html...
// Generating overview-tree.html...
// Generating allclasses-index.html...
// Generating index-all.html...
// Generating search.html...
// Generating index.html...
// Generating help-doc.html...
```

One last word; Javadoc is an old tool but that still gets some attention. You can now write your Javadoc using markdown and add external snippets of code in it that can be tested when you build your application. But that will be for another time.
</details>

## 364. What is a Template Method?
<details>
  <summary>Short Answer</summary>
A pattern from the gang of four.
</details>
<details>
  <summary>Less Short Answer</summary>

The template method pattern is very simple. It is about creating an abstract class with an abstract method. This abstract method is the template method itself. Then, you need to extend your abstract class and provide a specific implementation for the template that is used at runtime by all the other methods of your abstract class. Both `ArrayList` and `LinkedList` apply this pattern. They extend `AbstractList` and `AbstractCollection`. AbstractCollection has two abstract methods; `size()` and `iterator()`. And one method that throws an `UnsupportedOperationException`; `add(E e)`, that takes an element. So, implementing your own collection is very simple. You just need to extend AbstractCollection, implement `size()` and `iterator()`, and override `add(element)` if what you want to make is a mutable implementation. AbstractList extends AbstractCollection, and adds one abstract method, `get(int index)`, and three methods that throw an `UnsupportedOperationException`, `set(int, E)`, `remove(int)`, and `add(int, E)`. Same, implementing List is super simple. Just extend AbstractList. You have three methods to implement and four to override if you need to make it a mutable implementation.

```java
abstract class AbstractCollection<E> {
    abstract Iterator<E> iterator();
    abstract int size();
    boolean add(E e) {
        throw new UnsupportedOperationException();
    }
}
```

```java
abstract class AbstractList<E> extends AbstractCollection<E> {
    abstract E get(int index);
    
    // the following throw UnsupportedOperationException
    E set(int index, E e) {}
    E remove(int index) {}
    boolean add(int index, E e) {}
}
```

```java
class ArrayList<E> extends AbstractList<E> {
    // implements iterator() and size() overrides add(E)
}
class LinkedList<E> extends AbstractList<E> {
    // implements iterator() and size() overrides add(E)
}
```

One last word; the same goes for Maps. There is one class to extend, AbstractMap, with one abstract method, `entrySet()`. The two methods you need to override to make your implementation mutable are `put(K, V)` and `Entry.setValue()`. This template method pattern is really great and it can really make your life much easier.
</details>

## 365. How does the calling of super() work?
<details>
  <summary>Short Answer</summary>
It calls the super constructor of your class.
</details>
<details>
  <summary>Less Short Answer</summary>

Calling an other constructor is the first thing any constructor does. It can be a constructor from the same class or a constructor from a superclass. This pattern is actually problematic. As you can access fields from a subclass, when you are in a constructor from a superclass. And these fields may not be initialized even if they are final. So, it means that during the construction process of an object, you can observe the transition of a final field from their initial null value to their final value, which kind of defeats the point of being final. The `JEP 513` changed that. You can now execute some code before the call to the other constructor. Meaning that you can and you should conduct any initialization of your object before calling the super constructor. There is a restriction on what you can do. You cannot call any instance method before calling this super constructor. Eliminating the risk of executing some code from a subclass.

```java
class A {
    A() {
        IO.println("Message = " + message());
    }
    String message() {
        return "Hello";
    }
}
```
```java
class B extends A {
    final String message;
    B(String message) {
        this.message = message;
    }
    String message() {
        return this.message;
    }
}
// > var b = new B();
// Message = null 
```
```java
class B extends A {
    final String message;
    B(String message) {
        this.message = message;
        super();
    }
    String message() {
        return this.message;
    }
}
// > var b = new B();
// Message = Hello 
```

One last word; instead of letting the compiler calling the super constructor first for you, the good practice is to not call `super()` explicitly after you have initialized your object. One less place for bugs to hide. Neat.
</details>

## 366. What is the difference between an Executor Service and a Fork / Join Pool?
<details>
  <summary>Short Answer</summary>
A Fork / Join Pool is an Executor Service.
</details>
<details>
  <summary>Less Short Answer</summary>

Executor service is an interface and Fork / Join Pool is a class that implements this interface. The first interface is the Executor interface. It defines the submission of a Runnable and the Executor Service extends Executor. It supports Callables, returns the Future on a submission of a Callable, and defines two shutdown strategies. Usually, the implementation of Executor Services have one wait list in which they store the tasks you submit and a pool of thread. Each thread takes a task from this wait list and executes it. A Fork / Join Pool has one wait list per thread and each task is supposed to split itself, spawning at least two other tasks that are stored in the same wait list. Then, it implements the work stealing pattern, meaning that if a thread has an empty wait list, it can steal a task from another wait list. This has a cost when it comes to visibility issues and cache misses, but is necessary to keep all your threads busy.

```java
interface Executor {
    void submit(Runnable task);
}
interface ExecutorService extends Executor {
    <T> Future<T> submit(Callable<T> task);
    void shutdown();
    List<Runnable> shutdownNow();
}
class ForkJoinPool implements ExecutorService {}
```

One last word; there are two Fork / Join Pools running in your JVM. The Common Fork / Join Pool that runs your parallel streams and another one that runs your virtual threads. And they don't work exactly in the same way. But that's for for another time.
</details>

## 367. How does takeWhile() work?
<details>
  <summary>Short Answer</summary>
It acts like a door that closes on a Predicate.
</details>
<details>
  <summary>Less Short Answer</summary>

`takeWhile()` is an intermediate method of the Stream interface, and it takes a Predicate as a parameter. If your stream is not parallel, then it will evaluate the predicate for all the elements one by one. As long as the predicate evaluates to true, the elements are pushed to the downstream, but when it becomes false, then the stream is interrupted. If your stream is not ORDERED, and possibly parallel, then `takeWhile()` may push any subset of elements to the downstream that matches the predicate and interrupt the stream when it finds an element that does not. If your stream is ORDERED, then this subset is the longest sequence of matching elements, starting at the first element of your stream.

```java
var ints = Stream.of(2, 4, 1, 0, 1, 6, 3, 6, 2, 7);
ints
    .stream()
    .takeWhile(n -> n < 6)
    .toList();
// > [2, 4, 1, 0, 1]
```

One last word; in the case of an ORDERED parallel stream, `takeWhile()` has to manage an internal counter, shared among the different threads running your stream. It will hurt your performance. One more reason to think twice before using parallel streams.
</details>

## 368. What is padding?
<details>
  <summary>Short Answer</summary>
Padding is about adding unused bytes in memory.
</details>
<details>
  <summary>Less Short Answer</summary>

It has to do with memory alignment. Some CPUs are connected to their memory in a way that makes accessing some words, like 32-bit words or 64-bit words, faster if they are stored at addresses divisible by 4 or by 8. The JVM knows that and to optimize the read and write performance adds bytes when needed to make sure that all the old data is properly aligned in memory. It can also optimize the layout of your object in memory to make sure that padding is kept minimal.

```java
class Key {
    String name;
    short value;
    byte flag;
    int age;
    byte data
}
```

| Address      | Byte 0      | Byte 1 | Byte 2 | Byte 3      |
|--------------|-------------|--------|--------|-------------|
| 0x00BDE000   | Ref to name | Ref to name | Ref to name | Ref to name |
| 0x00BDE004   | value       | value  | flag   | padding     |
| 0x00BDE008   | age         | age    | age    | age         |
| 0x00BDE00C   | data        |        |        |             |
| 0x00BDE010   |             |        |        |             |

One last word; when you need to read a file that is not using any padding, you may come across alignment issues. Reason why, you can specifically read unaligned data with the Memory API from JDK 22. And that will be for another time.
</details>

## 369. How can you compare objects for equality?
<details>
  <summary>Short Answer</summary>
Your best choice is to use the `Objects.equals()` factory method.
</details>
<details>
  <summary>Less Short Answer</summary>

Of course, the most obvious choice would be to call `a.equals(b)`, but it can fail if a is null. So, if you want your code to be robust, you first need to check if a is null, and then if b is also null, then you may want to return true. And suddenly, something that was supposed to be super simple becomes a mess in your application. JDK 7 added this small utility class: `Objects`, that has an `equals()` method that does all this for you. It's not a revolution, it's just so much simpler.

```java
var u1 = null;
var u2 = new User(...);
var equals = u1.equals(u2); // :(
var equals = Objects.equals(u1, u2); // :)
```

One last word; Objects also has a `hashCode()` method that takes an object, and if this subject is null, it returns zero. Simple and useful.
</details>

## 370. What are the SOLID principles?
<details>
  <summary>Short Answer</summary>
A set of principles for object-oriented programming that you should know and follow.
</details>
<details>
  <summary>Less Short Answer</summary>

The SOLID acronym was coined by Ken Beck, author of several books on Test Driven Development and eXtreme Programming, among others. The `S` is for the Single Responsibility Principle. One reason to change your class or your method. One stakeholder, two is already too much. The `O` is the Open-Closed Principle. Open for extension and Closed for modification. You can implement it with composition, which makes it even more powerful. The `L` principle is the Liskov Substitution Principle, named after Barbara Liskov. It defines what inheritance is. If an instance of B behaves the same as an instance of A, to a point that you cannot tell which one is which, then B extends A. `I` is for Interface Segregation. In a nutshell, an interface should not have methods that you don't use. And `D` is for Dependency Inversion. If a module A depends on a module B at runtime, then B should depend on A at compile time. The two dependency arrows are opposite. This is what inversion means.

```md
SOLID Principle:
S: Single Responsibility Principle
O: Open-Closed Principle
L: Liskov Substitution Principle
I: Interface Segregation Principle
D: Dependency Inversion Principle
```

One last word; all this may sound like old stuff, and it is. These principles have been around for more than 25 years, but applying them will help you make your legacy code much easier to manage.
</details>

## 371. What is a megamorphic call?
<details>
  <summary>Short Answer</summary>
A method call that the JVM has a hard time optimizing.
</details>
<details>
  <summary>Less Short Answer</summary>

You write your code against interfaces, right? Like when you need a List, you make it a List and not an ArrayList. So, it means that at run time, the JVM needs to find the implementation you're calling because it's not in the bytecode. This is called a `virtual call` and it happens every time you call a method that can be overridden somewhere. But then, if the JVM realizes that at runtime, a particular virtual call always called the same implementation, then it can optimize things and make it like a non-virtual call, a regular call, which will be much faster. A megamorphic call is a call that cannot be optimized in that way because you have too many overriding versions of the method you're calling, and the JVM needs to check which one you are calling. And the bad news is that too many starts at three. So, a megamorphic call is a virtual call with at least three possible implementation.

```java
abstract class Shape {
    abstract double surface();
}
class Square extends Shape {
    double surface() { ... }
}
class Rectangle extends Shape {
    double surface() { ... }
}
class Triangle extends Shape {
    double surface() { ... }
}

double computeSurface(List<Shape> shapes) {
    return shapes.stream().mapToDouble(Shape::surface).sum();
}
```

One last word; with sealed types and pattern matching, you can eliminate all the virtual calls of your application. Will it be better performance-wise? Well, it is something worth checking. When it comes to performance, measure, don't guess.
</details>

## 372. How can you read and write unaligned elements?
<details>
  <summary>Short Answer</summary>
There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

You need to use the `Memory API` for that, from the Panama project. First, you create an Arena and then create a Memory Segment from this Arena. This Memory Segment can represent a portion of memory from the off-heap memory of your application or an array that lives on the heap. You can use the `set()` method to write some data to this Memory Segment that takes a Memory Layout, and offset and of course, a value. The Memory Layout and the offset you pass needs to be compatible. If you need to write some unaligned data, then you need to pass an unaligned Memory Layout. If you don't and you try to write at an offset that is not aligned, then you will get an IllegalArgumentException.

```java
try(var arena = Arena.openConfined()){
var segment = arena.allocate(10);
    segment.set(
        OfInt.JAVA_INT,
        0L, // aligned object
        10);
    segment.set(
        OfInt.JAVA_INT,
        1L, // unaligned object -> IllegalStateException
        10);
    segment.set(
        OfInt.JAVA_INT_UNALIGNED,
        1L, // unaligned offset -> OK
        10);
    
}
```

One last word; you need to keep in mind that there is an overhead when you read and write unaligned data. So, you should use this feature only if you absolutely need it.
</details>

## 373. How much memory does an object consume?
<details>
  <summary>Short Answer</summary>
It depends.
</details>
<details>
  <summary>Less Short Answer</summary>

It really depends!. It is even dependent on the machine that is running your application. If it is a 64-bit machine, odds are that an object will need more memory than on a 32-bit machine. Each object has a header that is made of one 32-bit and one 64-bit words on 32-bit machine or on a 64-bit machine, but your application lives in a heap up to 32 GB and two 64-bit words on 64-bit machine and heaps above 32 GB. Then there is a second overhead, which is due to alignment. For instance: an integer in an application that has a 64 GB heap on the 64-bit machine takes two 64-bit words. Then the integer itself, so 32 bits, and then 32 more bits of padding to preserve alignment. That's six 32-bit words, to carry one 32-bit word of information.

```java
var index = Integer.valueOf(10);

// 64 bits OS with > 32GB heap
// Header: 64 + 64 bits
// value = 10: 32 bits
// alignment: 32 bits
// total = 6 x 32 bits

// 32 bits OS or 64 bits OS with < 32GB heap
// Header: 32 + 64 bits
// value = 10: 32 bits
// Already aligned
// total = 4 x 32 bits
```

One last word; there are two ways of optimizing that. The first one is the project `Lilliput`, which consists in drastically reducing the size of the header, and the second one is the `Valhalla` project that removes the header completely for Value objects. But that will be for another time.
</details>

## 374. How can you add a snippet of code in your JavaDoc?
<details>
  <summary>Short Answer</summary>
There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually several. The first one consists in adding the snippet directly in your Java doc comment. It's nice, it works well, but you cannot validate this snippet at runtime like it was a unit test. So, there is a better way which consists in including a region of a class. You reference that class with a class tag and then the region you want to include in your JavaDoc. This class needs to live in a snippet-files directory of the package where the class that references the snippet lives. On the one hand, it's convenient because your IDE can read this class and render your JavaDoc on the fly, but on the other hand, Maven will have a hard time running all these classes as unit tests. So, you can also use a special option when you run your JavaDoc tool, which is `--snippet-path`.

```java
/**
 * The following method can be used in that way
 * {@snippet :
 *      var augmented = augment(List.of(1, 2, 3));
 * }
 */
List<Integer> augment(List<Integer> ints) {
    var newInts = new ArrayList<>(ints);
    var element = ints.getLast();
    newInts.add(element + 1);
    return newInts;
}
```

```java
/// 
/// The following method can be used in that way
/// {@snippet
///      file "AugmentTest.java"
///      class AugmentTest
///      region = "show-augment"
/// }
/// 
List<Integer> augment(List<Integer> ints) {
    var newInts = new ArrayList<>(ints);
    var element = ints.getLast();
    newInts.add(element + 1);
    return newInts;
}
```

```java
// in a snippet-files directory
public class AugmentTest {
    public id sometMethod() {
        // @start region = "show-augment"
        var augmented = augment(List.of(1, 2, 3));
        // @end
    }
}
```

One last word; and all this also works if you write your JavaDoc in Markdown. Neat.
</details>

## 375. What is an EnumSet?
<details>
  <summary>Short Answer</summary>
A Set.
</details>
<details>
  <summary>Less Short Answer</summary>

An EnumSet is a set that can hold some values of a single enum. The implementation stores them in a bit vector, which is very efficient both memory-wise and CPU-wise. There are several factory methods that you can use to create an EnumSet. `allOf()` puts all the enum values in the Set. `noneOf()`, gives you an empty EnumSet of the right type. Then you can choose the values you want to add one by one, and then you have this `complementOf()` method that takes another Set and that gives you the complement of this other Set.

```java
enum Colors {
    RED, YELLOW, GREEN, CYAN, BLUE, MAGENTA
}
var set = EnumSet.allOf(Color.class);
// > [RED, YELLOW, GREEN, CYAN, BLUE, MAGENTA]

var set = EnumSet.noneOf(Color.class);
// > []

var set = EnumSet.of(Color.RED, Color.BLUE);
// > [RED, BLUE]

var set1 = EnumSet.range(Color.RED, Color.CYAN);
// > [RED, YELLOW, GREEN, CYAN]

var set2 = EnumSet.complementOf(set1);
// > [BLUE, MAGENTA]
```

One last word; an EnumSet is modifiable, but you cannot add null elements to it. Why would add null elements to a Set? Which is expected, since it can only contain value from enums and enums cannot have null values.
</details>

## 376. What is Context Switching?
<details>
  <summary>Short Answer</summary>
Something you want to avoid.
</details>
<details>
  <summary>Less Short Answer</summary>

It has to do with concurrency. Doing too many context switches in an application is something that will hurt your performance badly. Reason why you need to avoid that. When a thread is running on one of the cores of your CPU, it is there with all the information it needs to run, the code, the data, and some other stuff. All this is stored in a cache and the registers of this core. This is what the context of this thread is. At some point, the operating system may decide to pause this thread and to give a hand to another one. So, all the data this thread uses is removed from the core to be brought back at a later time. Doing this takes in the order of 100 microseconds, which is quite a lot. It will happen, for instance, if this thread is executing some network call and is waiting for the data to be there, doing nothing. Reason why you should never do that with kernel threads.

One last word; using Virtual Threads help you preventing context switching to happen, since blocking a virtual thread does not block the kernel thread that is running it. One less bug to take care of in your application.
</details>

## 377. What is a SUBSIZED stream?
<details>
  <summary>Short Answer</summary>
A good candidate to be executed in parallel.
</details>
<details>
  <summary>Less Short Answer</summary>

SIZED means that you know how many elements the stream will process. For instance, a stream opened on any Collection is SIZED because you just need to call `size()` on the Collection to get this information. SUBSIZED means that if you split this stream in two sub-streams, then you still know how many elements each sub-stream will process. Not all Collections give you SUBSIZED streams. List do, if you split a list in two, you know how many elements you have in each sub-list, but Sets do not. Splitting a Set consists in splitting its internal array, and you do not know how many elements you have in the two sub-arrays you get. If you're unlucky, you may have zero element in the first one, and all the elements in the second one.

One last word; splitting a source is what parallel streams do. So, do not use parallel streams with a source of data that is not easily splittable. And even if it is, think twice before using parallel streams. It may hurt your application instead of improving it.
</details>

## 378. How can you get the number of characters in a String?
<details>
  <summary>Short Answer</summary>
You probably think that's an easy answer. Well, it's harder than what you think.
</details>
<details>
  <summary>Less Short Answer</summary>

It depends on what you call a character. You have a `length()` method on the String class. And if you check the JavaDoc carefully, you will see that it returns the number of Unicode Code Unit this String has. A Code Unit is used for 16-bit chars, but some Unicode characters may be encoded on two code units and even more than that. So, if your application is playing with characters encoded on two chars, then length does not return the number of characters of your string and you may end up with a string that displays only one character on your screen, but with a length of two or more.

```java
var string = "Hello";
var length = string.length();
// > 5

var string = "🍉";
IO.println("This is water melon: " + 🍉);
// > This is water melon: 🍉
var length = string.length();
// > 2
// \uD83C
// \uDF48
```

One last word, there are two notions; Code unit, which is a char, and Code Point, which is an int. And not all values of this int are valid. That will be for another time.
</details>

## 379. How can you limit the number of concurrent requests?
<details>
  <summary>Short Answer</summary>
That's the job of the Semaphore.
</details>
<details>
  <summary>Less Short Answer</summary>

There is indeed a `Semaphore` class in the JDK that you can use for that, and this is the nice way of doing that because your code is then saying what it does: "I want to limit the number of requests on this server". A wrong way of doing it would be to use a specific Executor Service for that and to fix the number of threads to your limit. It will also work, but it's a hidden way to achieve the same result, and it's dangerous for your application. But there is yet a third way, which consists in using a `Gatherer`. Stream your requests call `gatherer()`, pass a `Gatherers.mapConcurrent()`, which takes a max Concurrency integer and a mapper. Each mapping is executed in a Virtual Thread, perfect for IO requests, and the number of active mappings at a given time is limited by this max Concurrency integer. So, you have a free Semaphore doing the job for you internally.

```java
var semaphore = new Semaphore(10);
try {
    semaphore.acquire();
    scope.fork(Service::readData);
} finally {
    semaphore.release();
}
```

```java
var executor = Executors.newFixedThreadPool(10);
executor.submit(Service::readData);
```

```java
var requests = List.of(/* your requests */);
var result = requests.stream().gather(Gatherers.mapConcurrent(10, Service::readData)).toList();
```

One last word; do not use this pattern in a parallel stream because it will be a complete disaster. Stick to a normal stream, your code will be simpler and will work as intended.
</details>

## 380. How can you search for an element in a list?
<details>
  <summary>Short Answer</summary>
There is a very good pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

Of course, you can call `list.contains()`, which will tell you if the object you pass is present or not, or `indexOf()`, which will give you the first index of this object. These methods are slow because they scan all the elements of your list, one after the other, so if you have many elements in your list, it may take some time. If what you have is a list that was previously sorted, then you can call `Collections.binarySearch()`. It works if your objects are `Comparable`, or it can take a `Comparator` as an argument. The implementation uses a binary search algorithm that has a `log(n)` complexity. Two caveats. First, if your list is not sorted, it will not throw any exception and will return something, but it may take some time. Second, if the object you're looking for is present several times in the list, then you will get any one of the valid indexes.

```java
var ints = List.of(0, 2, 4, 6, 8);
var isPresent = ints.contains(4);
// > true
```

```java
var ints = List.of(0, 2, 4, 6, 8);
var isPresent = ints.indexOf(4);
// > 2
```

```java
var ints = List.of(0, 2, 4, 6, 8);
var indexOf4 = Collections.binarySearch(4);
// > 2

var indexOf5 = Collections.binarySearch(5);
// > -3
```

One last word; if the object is not in the list, then you will get `-index-1`, where index is the index at which this object would have been inserted without breaking the sorted order. Note that this number is negative to denote that the object was not found. And one very last word; Only use this pattern on `ArrayList` because this `log(n)` complexity is achieved only if you can access any element in constant time.
</details>

## 381. How can you compare arrays for equality?
<details>
  <summary>Short Answer</summary>
There is a pattern for that.
</details>
<details>
  <summary>Less Short Answer</summary>

When you think about it, it can be a little more complex than what you may think at first. As you know, Array itself is an object in Java, so it has an `equals()` method. But, this `equals()` method compare the two references of the arrays. So, in that sense, an array can only be equal to itself. Most of the time, what you need is to compare the content of your arrays. Saying, two arrays are equal, if the elements they contain are equal and in the same order. So, what you need in that case is one of the `Arrays.equals()` method. These methods take two arrays and can also take indexes to compare only a portion of the first array to a portion of the second array. And, you think you're done, well, you're not. Because an array can itself contain sub-arrays, and if you want to compare them with the same `Arrays.equals()` method, then you need to call another method, which is `Arrays.deepEquals()`. So, for simple arrays, you call `Arrays.equals()`, and for multi-dimensional arrays, you call `Arrays.deepEquals()`.

```java
var ints1 = new int[] { 1, 2, 3 };
var ints2 = new int[] { 1, 2, 3 };
var equals = ints1.equals(ints2);
IO.println(equals);
// > false
```

```java
var ints1 = new int[] { 1, 2, 3 };
var ints2 = new int[] { 1, 2, 3 };
var equals = Arrays.equals(int1, int2);
IO.println(equals);
// > true
```

```java
var ints1 = new int[] { 1, 2, 3 };
var ints11 = new int[] { ints1 };

var ints2 = new int[] { 1, 2, 3 };
var ints21 = new int[] { ints2 };

var equals = Arrays.equals(int11, int21);
IO.println(equals);
// > false
```

```java
var ints1 = new int[] { 1, 2, 3 };
var ints11 = new int[] { ints1 };

var ints2 = new int[] { 1, 2, 3 };
var ints21 = new int[] { ints2 };

var equals = Arrays.deepEquals(int11, int21);
IO.println(equals);
// > true
```

One last word; all these methods support null values in your arrays. Why would you put null values in an array? So, they will not fail in case of nulls and work with the following convention, two null values are equal. Again, don't put null values in your arrays.
</details>

## 382. How can you get the max of a Collection?
<details>
  <summary>Short Answer</summary>
There are patterns for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are actually several patterns with different pros and cons. If what you need is just to extract the max without transforming the elements of your collection or without filtering them, then `Collections.max()` is a good choice. It is a factory method, so you need to pass your collection and pass a Comparator if you need to get the max. Note that if your collection has null elements, you will get a `NullPointerException`. And if your collection is empty, you will get a `NoSuchElementException`. The second pattern is, of course, based on streams. Just call `stream()`, then `max()`, and pass your Comparator. And you will also get a `NullPointerException` if there is a null value in your stream. But if your stream is empty, you will get an empty Optional because `max()` returns an Optional, which is probably better when it comes to error handling.

```java
var ints1 = List.of(1, 2, 3, 4);
var max = Collections.max(ints, Comparator.<Integer>naturalOrder().reversed());
// > 1
```

```java
var ints1 = List.of(1, null, 3, 4);
var max = Collections.max(ints);
// > NullPointerException
```

```java
var ints1 = List.of();
var max = Collections.max(ints);
// > NoSuchElementException
```

```java
var stream = Stream.of(1, null, 3);
var max = stream.max(Comparator.naturalOrder());
// > NullPointerException
```

```java
var stream = Stream.<Integer>of();
var max = stream.max(Comparator.naturalOrder());
// > Optional.empty
```

One last word; be careful with the Stream pattern because you still need to pay the price of the creation of the stream, which is an overhead that you may want to avoid. So, unless there are specific stream features that you need, using the good old `Collections.max()` is probably your best choice.
</details>

## 383. What is jlink?
<details>
  <summary>Short Answer</summary>
A standard tool of the JDK.
</details>
<details>
  <summary>Less Short Answer</summary>

The JDK gives you two tools that work together to package and distribute your application as an executable or as an installer. The first tool is called `jlink`. It is part of the JDK distribution and it does exactly what it means. If your application is a modular application, it lists all the modules your application depends on and it does that even for the modules of the JDK itself. So, you get only the modules you need, stripping the ones you do not depend on. It also means that you need to be careful with the module you depend on, depending on a several megabytes module when all you need is a single class or two may not be the best idea.

```bash
> jlink
 --module-path \
    target/classes; \
    target/dependency \
 --add-modules \
    org.myapp.mymodule \ // your module
 --bind-services \
 --strip-debug \
 --no-header-files \
 --no-man-pages \
 --output myapp-image  // the output directory
```

One last word; once you have that, you can use `jpackage` to create an installer to distribute your application. It works on Windows, MacOS and various flavors of Linux. But, that will be for another time.
</details>

## 384. How can you use the preview features?
<details>
  <summary>Short Answer</summary>
There are two options for that. One for the compiler and another one for the JVM.
</details>
<details>
  <summary>Less Short Answer</summary>

You need to activate preview features at two levels. The first one is the compiler level. You add `--enable-preview` and then you need to specify either the version of the source you're using with `-source`, which could be between 8 and the version of the JDK you're using, or the version of the ByteCode you want to generate with `--target`, followed by the version between 8 and the version of the JDK you're using. And then you need to specify that you wish to run this code with the preview feature enabled, by adding the same option: `--enable-preview` to the Java command. So, in a nutshell, you cannot use preview features by accident. You need to tell the compiler that you want to activate them and at runtime you need to tell the JVM that you want to run them.

```java
public class MyClass {
    // lazyConstant is a preview feature of 26
    static final LazyConstant<String> CONST = LazyConstant.of(() -> "Hello World!");
    void main() {
        IO.println(CONST.get());
    }
}
// > javac MyClass.class
// error: LazyConstant is a preview API and is disabled by default.

// > javac --enable-preview MyClass.class
// error: --enable-preview must be used with either -source or --release

// > javac --enable-preview -source 26 MyClass.class
// Note: MyClass.java uses preview features of Java SE 26.
// Note: Recompile with -Xlint:preview for details.
```

One last word, this preview feature mechanism is useful because you can activate them on demand without having to download some separate elements of the JDK. So, it's easy to check for them, to play with them, and to provide feedback on the OpenJDK mailing list. If you feel something is missing or wrong. This is something you should definitely do.
</details>

## 385. What is a group in regular expessions
<details>
  <summary>Short Answer</summary>
Something very useful to analyze strings of characters.
</details>
<details>
  <summary>Less Short Answer</summary>

Groups are actually a feature of regular expressions specified outside of the JDK. A group is just a portion of your regular expression between parentheses, like on this example. With such a regular expression, you can analyze a string of characters, match it to get a Matcher, and if you have a match, then get the different elements you need from it. The nice thing is that you can give names to groups to make your code more expressive. You can specify the name of this group in that way, in your regular expression, and then if you have a match, you can get the values of the different groups by their names, which makes your code much more readable.

```java
var pattern = Pattern.compile("(\d+);([ a-zA-Z]+);([\\d]+)$");
var line = "12;New York;2 000 000";
var matcher = pattern.matcher(line);
if(matcher.matches()) {
    IO.println("id=" + matcher.group(1));
    IO.println("city=" + matcher.group(2));
    IO.println("population=" + matcher.group(3));
}
```

```java
var pattern = Pattern.compile("(?<id>\d+);(?<city>[ a-zA-Z]+);(?<population>[\\d]+)$");
var line = "12;New York;2 000 000";
var matcher = pattern.matcher(line);
if(matcher.matches()) {
    IO.println("id=" + matcher.group("id"));
    IO.println("city=" + matcher.group("city"));
    IO.println("population=" + matcher.group("population"));
}
```

One last word; Remember that you have a Stream pattern to analyze a long text with a regular expression, in a lazy way. If what you're looking for is the first occurrence of something, then this pattern is the one you want to use.
</details>

## 386. What is a canonical constructor?
<details>
  <summary>Short Answer</summary>
A constructor.
</details>
<details>
  <summary>Less Short Answer</summary>

A canonical constructor has to do with `Records`. When you declare a record, you do not need to write its constructor. You just declare the components of this record and the compiler generates the constructor that takes these components for you. This constructor that takes all the components is called the canonical constructor. Records have been designed in such a way that you cannot create a record instance without calling its canonical constructor. Even if you create more constructors for your record, then you need to call this canonical constructor. And even deserialization follows this specification. So, if you have validation rules in a canonical constructor, you have the guarantee that they will be executed for all the instances of this record without any exception.

```java
record Point(int x, int y) {
    // another constructor...
    Point() {
        // ...needs to call the canonical constructor
        this(0, 0);
    }
}
// calls the canonical constructor
var p0 = new Point(1, 1);
var p1 = new Point();
```

One last word; when you think about it, record is the only kind of class that offers this guarantee. For regular classes, deserialization does not call any constructor and so it's not possible to validate your instances in that case.
</details>

## 387. What is the stack of a thread?
<details>
  <summary>Short Answer</summary>
A portion of memory.
</details>
<details>
  <summary>Less Short Answer</summary>

Fortunately, this is something you do not need to take care of in Java, as it is managed for you by the API. In a nutshell: the stack of a thread is the portion of memory used by a thread to store everything it needs. It stores all the local variables created by the code it executes and can have references to the heap. References themselves live on the stack and the memory referenced lives on the heap. What lives on the stack is not shared. Each thread has its own and it's not the case for the heap, of course, where all the threads of your application can read and write data. The heap is where race conditions can happen. No race condition for what you have on the stack.

```mermaid
flowchart TB

    T1["Thread 1<br/><br/>Register<br/><br/>Program Counter<br/><br/>Stack"]
    T2["Thread 2<br/><br/>Register<br/><br/>Program Counter<br/><br/>Stack"]
    T3["Thread 3<br/><br/>Register<br/><br/>Program Counter<br/><br/>Stack"]

    HEAP["Heap<br/><br/>(shared by all threads)"]

    T1 --- HEAP
    T2 --- HEAP
    T3 --- HEAP

    style T1 fill:#f57c00,color:white,stroke:white,stroke-width:2px
    style T2 fill:#69b342,color:white,stroke:white,stroke-width:2px
    style T3 fill:#888888,color:white,stroke:white,stroke-width:2px
    style HEAP fill:#4778c5,color:white,stroke:white,stroke-width:2px
```

One last word, threads are a system resource and the size of the stack is fixed at your system level. It may vary from one operating system to the other, but it's typically several megabytes of memory.
</details>

## 388. How can you format a String of characters?
<details>
  <summary>Short Answer</summary>
There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There are several solutions given to you by the JDK. The simplest one is probably the `format()` factory method of the String class. It takes a format as a first argument, and then the objects you want to pass to this format to render them as a String. This format is inspired by this horrible format from the C `printf()` function that everybody knows. It is described in the Javadoc of the Formatter class, and there are some differences between the C `printf()` and the Java Formatter. For instance, the errors are not handled in the same way, and some customization has been made.

```java
var format = "d = %+6.4f%n";
String.format(format, Math.PI);
// > d = +3.1416

String.format(format, Math.E);
// > d = +2.7183
```

```java
var format = "d = %+6.4f%n";
String.format(Locale.FRANCE, format, 10);
// > IllegalFormatConversionException
```

One last word; thread safety, may be an issue when it comes to formatting strings. You may think that sharing your formats is a good idea and will save you some resources, but you need to be careful because they carry some mutable state, something you need to be aware of.
</details>

## 389. How can you replace all the elements of a list?
<details>
  <summary>Short Answer</summary>
There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

There is a factory method in the Collections factory class, called `replaceAll()`, which, as its name suggests, replaces all the elements of a collection with another one. It takes a List as a first parameter, and then the value you want to replace, and the value you want to replace the old value with. And that's basically it. It supports the replacement of null values, which is great because you can use this pattern to replace the null values you may have in your list with a default value, for instance. If you check the implementation of the method, you will see that it's also kind of optimized. Depending on the size and the nature of your list, it may use indexes to access your elements or a ListIterator.

```java
var ints = Arrays.asList(1, 1, 0, 0, 3, 3);
var b = Collections.replaceAll(ints, 0, 2);
// > true
IO.println(ints);
// > [1, 1, 2, 2, 3, 3]
```

```java
var ints = Arrays.asList(1, 1, null, null, 3, 3);
var b = Collections.replaceAll(ints, null, 2);
// > true
IO.println(ints);
// > [1, 1, 2, 2, 3, 3]
```

```java
var ints = Arrays.asList(1, 1, 2, 2, 3, 3);
var b = Collections.replaceAll(ints, 2, 5);
// > true
IO.println(ints);
// > [1, 1, 5, 5, 3, 3]
```

One last word; this method returns true if the element to be replaced was found in the list, which does not mean that your list was modified because you could have asked to replace it with the same element. Why would you do that? I don't know, but the API designers thought about it.
</details>

## 390. Why should you favor immutability?
<details>
  <summary>Short Answer</summary>
For many good reasons.
</details>
<details>
  <summary>Less Short Answer</summary>

Okay, let me go through some of them. When your object are non-modifiable, you don't need to bother about the state they carry. It is the state you created them with. So, debugging is much simpler because you do not need to track when the state was modified. And it is simpler also in concurrent environment. Non-modifiability comes with built-in thread safety. A race condition can only occur when you have a write operation. And here, the only write operation you have is the creation of your object. So, if you are using records or classes with final instance fields, then the creation of your object is protected against race conditions. So, non-modifiability makes your job much easier when it comes to bug hunting in your applications.

```bash
1. It's easier to track the state of your objects
2. Non-modifiability comes with built-in thread safety
3. Final fields are visible when you exit the contructor
```

One last word; immutability will even bring better performance when Valhalla delivers value classes. And stop making fun of Valhalla not coming anytime soon because it is coming sooner than you expect.
</details>

## 391. How can you reverse the elements of a List?
<details>
  <summary>Short Answer</summary>
It's a little more tricky than what it seems. 
</details>
<details>
  <summary>Less Short Answer</summary>

There is a factory method in the Collections factory class, simply called `reversed()`, that does exactly that. Note that there are several traps in this method. First, this method takes a List and not a Collection. Just because a collection is not ordered, so it does not make sense to try to reverse the Collection. Second, this method modifies your list. So, your list needs to be modifiable. And it also needs to have a ListIterator that supports the set operation. It's the case for ArrayList, LinkedList, and even the list you get when you call `Arrays.asList()`, but this is still something you need to keep in mind if your application uses other implementations. But you also have a `reversed()` method added as part of the SequentialList interface extended by List. This `reversed()` method returns a view on your original List without modifying it. So, it also works on non-modifiable lists. Note that this view is modifiable if the original list is itself modifiable. And in that case, modifying the view modifies the original List.

```java
var ints = List.of(1, 2, 3, 4);
ints = new ArrayList<>(ints);
var reversed = Collections.reversed(ints);
IO.println(ints);
// > [1, 2, 3, 4]

IO.println(reversed);
// > [4, 3, 2, 1]

reversed.clear();
IO.println(reversed);
// > []

IO.println(ints);
// > []
```

One last word, using `Collections.reversed()` may be costly as it needs to process all your list to reverse it. Creating a view is a lightweight process because what you get is a wrapper that operates lazily on your List.
</details>

## 392. What are the characteristics of a Collector?
<details>
  <summary>Short Answer</summary>
There are three of them. 
</details>
<details>
  <summary>Less Short Answer</summary>

They are defined in a `Collector.Characteristics` enumeration and are used by the Stream API implementation to use your Collector properly. The first one is `CONCURRENT` and it says that this collector supports concurrency. For the stream API, it means that the parallel stream can use your Collector normally. The second one is `UNORDERED`. It means that you're collecting your data in a container that does not care about the order in which it receives elements. That is the case for the `Collectors.toSet()` collector, for instance. This property can be used to relax some constraints for the computation of parallel streams, for instance. And the last one is `IDENTITY_FINISH`. It means that the finisher of your collector is the identity function. So, the implementation does not need to call it. That's the case for `Collectors.toList()` or `Collectors.toSet()`, but it is not the case for the `Collectors.joining()` for instance.

```java
interface Collector {
    enum Characteristics {
        CONCURRENT,
        UNORDERED,
        IDENTITY_FINISH
    }
}
```

One last word; Unfortunately, setting the `CONCURRENT` characteristics to true does not magically make your collector concurrent, providing a thread safe implementation is your responsibility.
</details>

## 393. How does ScopedValue inheritance work?
<details>
  <summary>Short Answer</summary>
I don't see a short answer to this one.
</details>
<details>
  <summary>Less Short Answer</summary>

This inheritance term comes from `ThreadLocal` variables, but `ScopedValue` work in a different way. First, you bind a ScopedValue to a value, and then you call a method that sees this binding. Now, the question is if this method creates new threads, can these threads see the ScopedValue bindings that you defined? And the default answer is no, but there is one important exception. If this method creates a `Structured TaskScope`, then the bindings are seen from the virtual threads created by this Structured TaskScope. The reason is that none of these virtual threads can escape the scope of the original method call, so the bindings cannot escape this scope neither.

```java
var LICENCE_KEY = ScopedValue.newInstance();
String result = ScopedValue.where(LICENCE_KEY, "Key").call(() -> process());

String process() {
    // the binding is seen there
    executorService.submit(
            () -> {
                // but not there
            }
    );
}
```

```java
var LICENCE_KEY = ScopedValue.newInstance();
String result = ScopedValue.where(LICENCE_KEY, "Key").call(() -> process());

String process() {
    try(var scope = StructuredTaskScope.open()) {
        scope.fork(() -> {
            // and is seen there
        });
    }
}
```

One last word; ScopedValue are a great replacement for ThreadLocal variables that you should now use. They do not work in the same way, and because you can control their lifecycle when you bind them, they are much safer for your application.
</details>

## 394. Can you build an object without calling its constructor?
<details>
  <summary>Short Answer</summary>
No
</details>
<details>
  <summary>Less Short Answer</summary>

Actually you can. The Java language is designed in such a way that calling a constructor is the only way to create an object. Of course, you can create factory methods that you call from your application code so that this constructor call does not appear in this application code, but this factory method does call the constructor. This is how Java was designed from the beginning. But, there is one exception to that, which is `Serialization`. When you deserialize an object, the deserialization mechanism does not call the constructor of that object. It bypasses it, which is actually a security issue because if you have some validation rules in your constructor, they will be bypassed by the deserialization mechanism, allowing corrupted objects to live in your application.

```java
class User {
    User() { /* not called */}
}
var path = Path.of("object.ser");
try (var ois = new ObjectInputStream(Files.newInputStream(path))) {
    User user = ois.readObject();
} catch(/* exeptions */) {}
```

```java
record User {
    User() { /* called */}
}
var path = Path.of("object.ser");
try (var ois = new ObjectInputStream(Files.newInputStream(path))) {
    User user = ois.readObject();
} catch(/* exeptions */) {}
```

One last word, records were created after serialization was implemented, and they are an exception to the exception. Deserialization does call your record constructors and their validation rules. There is no way you can create a record without calling its canonical constructor. One more reason to use them wherever you can.
</details>

## 395. What are the differences between Collections and Streams?
<details>
  <summary>Short Answer</summary>
They are different interfaces.
</details>
<details>
  <summary>Less Short Answer</summary>

The two concepts are in fact fundamentally different, in the way that a Collection carries elements where a Stream does not. The Collection interface defines how you can add and remove elements and how you can iterate on them. The Stream interface on the other hand defines how you can process elements, typically map, filter, and reduce them. So, the two concerns, managing elements and processing them, are very cleanly separated in two different interfaces. This separation is very powerful because it allows streams to connect to any source of data, Collections of course, but also String of characters, regular expressions, files, file systems, network sockets. The limit is your imagination.

```java
interface Spliterator<E> {
    boolean tryAdvance(Consumer action);

    int characteristics();
    // may return null
    Spliterator<T> trySplit();

    // may return Long.MAX_VALUE
    long estimateSize();

    // And some default methods
}
```

One last word; connecting a stream to a custom source of data is not that hard. You need to implement the Spliterator interface, which is not easy but not impossible, and to pass the Spliterator to the `StreamSupport.stream()` factory class. Neat.
</details>

## 396. Why should you favor composition over inheritance?
<details>
  <summary>Short Answer</summary>
Because it's written in the manual.
</details>
<details>
  <summary>Less Short Answer</summary>

You read the f*** manual, didn't you? The question you should ask yourself is the following. When you need to add a given behavior to an object, should you create a method on that object, or should you create a delegate that would implement this behavior? Imagine this is the year 2005, and you need to marshal your object in XML. Solution one: you create a `toXML()` method on that class. And solution two: you create this `toXML()` method in a factory class somewhere else. Now, this is 2025, 20 years later, and you do not need this XML anymore, what you need is JSON. In the solution one, you add a `toJSON()` method, but the real question is what do you do with this now useless `toXML()` method? From a functional point of view, this is dead code. Odds are that you will decide to keep it because it would be too costly to refactor your application to remove all the calls to this method. In solution two, you just throw away the class because nobody should be calling it anymore. Composition makes the decoupling of the different modules of your application much easier. And if you think this is just about organizing your application in a better way, well, you may think again. This is about making your code easier to dispose of when you do not need it anymore, thus preventing dead code to stay there and to plague your application.

One last word; it was written in the manual more than 30 years ago. The GoF was published in 1994, and even if it's always better to fully understand the rules you need to follow, sometimes it's more important to just follow them even if you do not fully understand them.
</details>

## 397. What is flattenning?
<details>
  <summary>Short Answer</summary>
Flattening is about copying the content of an object instead of creating a reference to it.
</details>
<details>
  <summary>Less Short Answer</summary>

Suppose you have an ArrayList of Integers, and inside this ArrayList there is an Array and this array contains references to Integer object. This is inefficient CPU wise and memory wise. CPU wise because every time you need to read the value of an element, you need to first follow the reference to this element which may lead to a cache miss and a big performance hit. Memory wise, because all you need is to store a 32-bit int but because it is wrapped in an Integer object, you end up storing a reference, then an object with a header and possibly some bytes to preserve alignment in memory. That may represent
128 bits in the memory of your application. Flattening is about storing this Integer as a value, getting rid of the reference and the object.

One last word; it may look simple, but it is actually really really complex and this is what Valhalla is doing. Valhalla create this notion of value objects, that is objects that are just carrying a value, and that can be flattened. There are some very strong constraints on flattening but that will be for another time.
</details>

## 398. How can you generate predictable Random numbers?
<details>
  <summary>Short Answer</summary>
The series of random numbers is always repeatable.
</details>
<details>
  <summary>Less Short Answer</summary>

When you create an instance of the random class, you initialize the series of random numbers that you can get one at a time with the various methods of the class: `nextInt()`, `nextDouble()`, and the like. You can give a seed when you create this instance, and for a given seed, you will always get the same series. This may be very useful when you want to write tests, for instance. If you do not provide any seed, then the seed is generated from `System.nanoTime()`.

```java
var random = new Random();
var rands = rand.ints(5, // # of rands
        0, 10) // bounds
        .boxed().toList();
// hard to reproduce!
// > [9, 5, 3, 7, 3]
```

```java
var random = new Random(314L);
var rands = rand.ints(5, // # of rands
        0, 10) // bounds
        .boxed().toList();
// always the same series!
// > [1, 5, 3, 0, 2]
```

One last word; predictability is a different topic. Having non-predictable random series is harder than it seems. You can use the `SecureRandom` class instead of Random, which is the preferred random generator for cryptographic and security applications. The series generated still depend on the seed, but it's harder to predict.
</details>

## 399. What are the components of a Collector?
<details>
  <summary>Short Answer</summary>
An initializer, an accumulator, a combiner, and an optional finisher.
</details>
<details>
  <summary>Less Short Answer</summary>

That makes three mandatory components and one that is optional. In a nutshell, a Collector collects elements in a mutable container and can optionally transform it before returning it. So, you need an operation to create this mutable container. That's the initializer and it's modeled by a Supplier. Then, you need a way to add the elements that are pushed to this Collector, to this container. That's the accumulator and it's a `BiConsumer`. It modifies the container. In case this accumulation is performed in parallel, you may have one instance of your container per Thread. And at the end of the day, you need to combine them. That's the job of the combiner, which is a `BinaryOperator`. It may or may not modify the containers it gets. And the last element maps the final modifiable container to something else and that's a job for a `Function`. There are cases where this function is the identity function.

```java
var collector = Collector.<String, ArrayList<String>, ArrayList<String>>of(
        () -> new ArrayList<>(),
        (list1, e) -> list1.add(e),
        (list1, list2) -> {
            list1.addAll(list2);
            return list1;
        },
        list -> list
);
```

```java
var collector = Collector.<String, StringBuilder, String>of(
        () -> new StringBuilder<>(),
        (sb, s) -> sb.append(e),
        (sb1, sb2) -> sb1.append(sb2),
        sb -> sb.toString()
);
```

One last word; the Collector interface does not depend on the stream API. It is completely independent. So, you can use a Collector to collect your data as you see fit. And by the way, that's also the case for the `Gatherer` interface. But, that will be for another time.
</details>

## 400. Can you bind mutable objects to ScopedValues?
<details>
  <summary>Short Answer</summary>
Yes, but I don't think you should.
</details>
<details>
  <summary>Less Short Answer</summary>

Mutability always comes with race condition problems. The only way you can be sure that there is no possible race condition in your code is when you have only one thread that executes everything. And it is true for ScopedValues. ScopedValues are not related to multi-threading. You can call a task modeled by a Runnable or a Callable and define a binding for ScopedValues variable that is available in the scope of this task. If you are sure that no thread is created in this task, then binding a mutable variable is safe. If not, then you need to manage the possible race conditions yourself.

```bash
1. ScopedValues bindings can be accessed concurrently
2. If so, thread safety is your reponsibility
3. Keeping the bound variables non-modifiable is much safer
```

One last word; stay safe. Stay away from binding mutable values. It's not because you can do something that you should do it.
</details>

## 401. What is the difference between a Stream and an Iterator?
<details>
  <summary>Short Answer</summary>
They are not the same interface.
</details>
<details>
  <summary>Less Short Answer</summary>

There are some similarities between both. For instance, both can be defined on almost any source of data or even no source at all. You can create iterators and stream that are not backed by any kind of in-memory data structure. Iterators have two main methods, `hasNext()` to check if there are more elements to consume and `next()` that returns the next element. You can also call `remove()` to remove the current element and `forEachRemaining()` to pass the remaining element to a Consumer. A stream on the other hand does not give you elements one after the other. A stream can define a data processing pipeline made of `map()`, `filter()`, and `reduce()` calculations, mostly, and that you can decide to conduct in parallel. And where an iterator can remove elements from its source of data, the specification of a stream states that it should not modify its source.

```java
interface Iterator<E> {
    boolean hasNext();
    E next();
    default remove() {...}
    default forEachRemaining(Consumer<E> consumer){...}
}
```

One last word; for the list, you also have a ListIterator interface that gives you the classical forward iteration, but also a backward navigation with `hasPrevious()` and `previous()`.
next.
</details>

## 402. What is the difference between equals() and compareTo()?
<details>
  <summary>Short Answer</summary>
`equals()` returns a boolean and `compareTo()` returns an int.
</details>
<details>
  <summary>Less Short Answer</summary>

Equals is a method from the Object class that you can call on any object, `compareTo()` on the other hand is defined on the Comparable interface. Many objects from the JDK implement this interface, String, all the wrapper types like Lnteger or Double. And of course, any class of your application can implement this interface. `equals()` return true when two objects are equal. `compareTo()` returns a negative number if this is lesser than other, or a positive number if this is greater than other, and 0 if this and other are equal. So, `compareTo()` and `equals()` should be consistent. Two objects that are equal should return 0 if compared to one another, and two different objects should not return 0 when compared to one another. And breaking such a contract can bring very nasty bugs at run time in your application.

```java
class Object {
    boolean equals(Object other){...}
}

interface Comparable<T> {
    int compareTo(T other);
    // returns a negative number if this < other
    // returns a positive number if this > other
    // returns 0 if this.equals(other) is true
}
```

One last word; you may have surprises when comparing BigDecimal objects. BigDecimal has surprising rules when it comes to equality. For instance, 1.0 is not equal to 1.00.
</details>

## 403. What is a Duration?
<details>
  <summary>Short Answer</summary>
A class
</details>
<details>
  <summary>Less Short Answer</summary>

Duration is a class from the Date and Time API. It models a given amount of time. This amount of time is modeled internally in seconds and nanoseconds. And this is really important. You need to be careful because specifying an amount of time in seconds is not the same as specifying it between two dates, for instance, because of daylight savings effect. If you need to express the duration in days, the Javadoc tells you that these days are 24 hours, which is not always the case as some days may have leap seconds.

```java
class Duration {
    // private constructor
    static Duration of(long, TemporalUnit);
    static Duration ofSeconds(seconds);
    static Duration ofSeconds(seconds, nanoAdjustment);
    
    static Duration ofNanos(..);
    static Duration ofMillis(..);
    // a minute is 60 seconds
    static Duration ofMinutes(..);
    // a minute is 3600 seconds
    static Duration ofHours(..);
    // a minute is 24 hours
    static Duration ofDays(..);
}
```

One last word; the Duration class, as many other classes from the JDK, will become a value class when Valhalla is there. Valhalla, when? You think, well, sooner than you expect.
</details>

## 404. How can you get the bytes of a String?
<details>
  <summary>Short Answer</summary>
There is a method for that.
</details>
<details>
  <summary>Less Short Answer</summary>

The method is `getBytes()`, but it may not do exactly what you think. As you know, a String wraps an array of bytes called value. It used to be an array of chars, but it's now an array of bytes. It also has a coder field, which can take the LATIN1 value or the UTF16 value. So when you call `getBytes()` the array of bytes is encoded using the coder of the string. What you get is an encoded String using the default Charset. So maybe it's a good idea to use an explicit Charset if you want a predictable outcome for this method. So instead of using `getBytes()`, you can also use `Charset.newEncoder().encode()` method.

```java
class String {
    final byte[] value;
    final byte coder;

    byte[] getBytes() {
        return encode(Charset.defaultCharset(), coder(), value);
    }
}
```

```java
var string = "Hello Duke!";
byte[] bytes = 
    // or the Charset you need
    Charset.defaultCharset()
            .newEncoder()
            .encode(CharBuffer.wrap(string));
```

One last word; Remember that if you have not set the default Charset in your application, the JVM reads it from your operating system. So if you write your application in a country and deploy it in a cloud environment in another country, you may get a different Charset when you write and test your application and when you run it in your deployment environment, something you need to be aware of.
</details>

## 405. What is a nested class?
<details>
  <summary>Short Answer</summary>
A class.
</details>
<details>
  <summary>Less Short Answer</summary>

Most of the time, a class is written in its own text file that has the same name of the class it contains. That's the classical way of writing Java classes. But you can also define classes in other ways. And one of them is to define a class within a class. This class is called a nested class. There are two types of nested classes: static and non-static. Non-static nested classes are called inner classes. As they are static, static nested classes can only access non-static members of the enclosing class through instances of this class. Other than that, thes nested class can access the private members of its enclosing class.

One last word; Note that the static nested class can be loaded in your application independently of its enclosing class. If this enclosing class is not referenced by the nested class, something you need to be aware of.
</details>

## 406. What is a raw type?
<details>
  <summary>Short Answer</summary>
A source of endless discussions on reification.
</details>
<details>
  <summary>Less Short Answer</summary>

It has to do with generics and the way they were implemented in 2005. The goal back then was to add generic types into the Java language while preserving the backward compatibility of the existing code without having people to recompile their applications. To preserve the backward compatibility with all the existing pre-Java 5 code written without generics. The decision was made to define the raw type of a parameterized type as the type without any value for the parameter. Thus, the raw type of `List<String>` is simply List.

```java
var string = new ArrayList<String>();
var objects = new ArrayList(); // this is the raw type avoid using it!

void addToList(List objects, Object o) {
    // you can add any object to the raw type
    objects.add(o);
}
```

One last word; Apart from legacy applications, raw types should not be used because it prevents the compiler from checking if you pass the right type to a method or add the right object to a List. Remember that because of type erasure, this check cannot be done at run time.
</details>

## 407. What are suppressed exceptions?
<details>
  <summary>Short Answer</summary>
Some exceptions that you could not see without this mechanism.
</details>
<details>
  <summary>Less Short Answer</summary>

It has to do with the try with resources statement. With this pattern, you can open several resources in the same declaration. And you can have a problem if you open several resources and several of them throw exceptions. Only one of them can be thrown. So, when this pattern was designed, people came with a new mechanism to be able to report all of them. A method was added on the `Throwable` class called `addSuppressed()`. These other exceptions are then added to the first one and you can analyze them with the `suppressed()` method that gives you an array of these exceptions. This is a mechanism you can use in your application when you need to return several unrelated exceptions at the same time.

```java
class WeirdResource implements AutoCloseable {
    // you cant close this resource
    public void close() throws IOException {
        throw new IOException("Cant close!");
    }
}
// what a great name for a method!
void process() {
    try(var weird = new WeirdResource()) {
        // throws a runtime exception
        throw new RuntimeException("Oops!");
    } // calls close, that throws an IOException
}

try {
    process();
} catch (Exception e) {
    IO.println(e.getMessage());
    IO.println("# suppressed: " + e.getSuppressed().length);
    IO.println(e.getSuppressed()[0].getMessage());
}
// this is the RuntimeException
// > Oops!
// it holds 1 suppressed exception
// > # suppressed: 1
// the message of this exception
// > Cant close!
```

One last word; You can also build an exception by passing an other exception to it. But these other exceptions should be the cause of this exception. So, there is a precise relationship between both. Suppressed exceptions are for unrelated exceptions.
</details>

## 408. What does the Object.wait() method do?
<details>
  <summary>Short Answer</summary>
It waits. But maybe not in the sense that you may have in mind. 
</details>
<details>
  <summary>Less Short Answer</summary>

It has to do with concurrent programming. `Object.wait()` is probably some kind of legacy method now that you may want to avoid. First, you can only call `wait()` in a synchronized block. Calling wait means that the thread that you're in cannot advance until something is happening. Imagine a consumer thread and there is nothing to consume. Well, you need to wait until another thread produces something. If you call `wait()`, then your thread will wait and there are only two ways to awake it. The first one is for another thread to call `notify()` or `notifyAll()` in a block synchronized on the same object as the one where `wait()` was called. And the second one is just to interrupt the thread.

```java
Object key = new Object();
synchronized(key) {
    if(noObjectToCosume()) {
        // parks and let other threads enter the synchronized block
        key.wait();
    }
    // ...
}
synchronized(key) {
    produce();
    // awake all the waiting threads
    key.notifyAll();
    // ...
}
```

One last word; `wait()` and `notify()` was a way to implement a producer-consumer pattern before Java 5 and the `java.util.concurrent` API. That was in 2004. With this API, you can use Lock and Condition to do the same, or use one of the implementation of BlockingQueue.
</details>

## 409. How can you shut down an ExecutorService?
<details>
  <summary>Short Answer</summary>
There are several patterns for that.
</details>
<details>
  <summary>Less Short Answer</summary>

It depends on how abruptly you need to shut down your executor service. First, you can call `shutDown()`, which initiates a shutdown sequence. This call returns immediately. Your executor does not accept any more task, but will let the running tasks finish their job. And then you can call `awaitTermination()` and pass a timeout as an argument. This method returns a boolean at the end of the timeout, telling you if some tasks are still running. And of course, it can also return earlier if no task is running. But the impatient way of closing this executor is to call `shutdownNow()`. This call immediately interrupts the running threads and returns a list of the tasks that were submitted to the executor service but did not get a chance to run.

```java
var executor = Executor.newFixedThreadPool(2);
// initiate the shutdown sequence
executor.shutdown();
// wait for 1 second
boolean done = executor.awaitTermination(1, TimeUnit.SECONDS);
if(!done) {
    // interrupt everything
    var remainingTasks = executor.shutdownNow();
}
```

One last word; There is no way to stop a thread from the outside. The `Thread.stop()` method has been deprecated years ago and now throws an UnsupportedOperationException. So when you submit a task to a thread, you need to make sure that it reacts correctly to this InterruptedException.
</details>

## 410. What is a Visitor?
<details>
  <summary>Short Answer</summary>
A design pattern very few people understand. 
</details>
<details>
  <summary>Less Short Answer</summary>

The visitor pattern is probably the most complicated and less used pattern of all. It's really is to add some behavior to a hierarchy of objects without adding any method on them, which is quite disturbing because in Object Oriented Programming, precisely, behavior is implemented with methods. The objects you need to visit must have an `accept()` method that takes your Visitor as a parameter. This `accept()` method calls back a method from your Visitor passing themselves as an argument. So in a nutshell, you create a Visitor object, you call `accept()` on the root object of the hierarchy you want to visit. This root object needs to dispatch your Visitor to all the objects that need to be visited. And so your Visitor can gather information from these objects. It can then aggregate this information in some form of results. All your object hierarchy does is that it implements the dispatching of the Visitor and the callbacks. The business behavior is implemented in your different Visitor implementations.

```java
class Book {
    String title;
    Book(String title) {
        this.title = title;
    }
    void accept(Visitor visitor) {
        visitor.visitBook(this);
    }
}
class Pen {
    String color;
    Pen(String color) {
        this.color = color;
    }
    void accept(Visitor visitor) {
        visitor.visitPen(this);
    }
}
class StringVisitor implements Visitor {
    String message = "I visited the following:";
    void visitPen(Pen pen) {
        message += "\nA pen: " + pen.color;
    }
    void visitBook(Book book) {
        message += "\nA book: " + book.title;
    }
}

class ShoppingCart {
    Book book;
    Pen pen;
    ShoppingCart(Book book, Pen pen) {
        this.book = book;
        this.pen = pen;
    }
    void accept(Visitor visitor) {
        book.accept(visitor);
        pen.accept(visitor);
    }
}
class Pen {
    String color;
    Pen(String color) {
        this.color = color;
    }
    void accept(Visitor visitor) {
        visitor.visitPen(this);
    }
}
class StringVisitor implements Visitor {
    String message = "I visited the following:";
    void visitPen(Pen pen) {
        message += "\nA pen: " + pen.color;
    }
    void visitBook(Book book) {
        message += "\nA book: " + book.title;
    }
}
var shoppingCart = new ShoppingCart(new Book("Pride and Prejudice"), new Pen("Blue"));
var visitor = new StringVisitor();
shoppingCart.accept(visitor);
IO.println(visitor.message);
// > I visited the following
// A book: Pride and Prejudice
// A pen: Blue
```

One last word; This double dispatch thing is not that easy to get right and may look like an overhead in your object model code. Fortunately, Data Oriented Programming gives you the exact same feature without all this overhead, but that will be for another time.
</details>

## 411. How can you create an Iterator on an array?
<details>
  <summary>Short Answer</summary>
It is actually trickier than it seems.
</details>
<details>
  <summary>Less Short Answer</summary>

The simplest solution would be to call `iterator()` on your array, but you cannot because there is no such method. You also have this factory class called Arrays, with plenty of very useful methods in it, but it doesn't have anything to do that. So for this one, you're really on your own. The simplest pattern you can think about is to call `iterator()` on `Arrays.asList()` that wraps your array in a list. It works well. It is a lightweight way of doing it, with no duplication of your array, nor traversing of its elements. But it doesn't work for arrays of primitives. If you try, you will get a list with only one element, your array, and this is usually not what you want. Of course, you can stream your array and call `toList()` and then create an iterator on this list, but that would require the creation of a stream and the duplication of your array. What you can do is create a Split iterator and then call `iterator()` on it. You don't need to create any stream, you don't need to duplicate your array, and you don't need to traverse your data, neither.

```java
var strings = new String[] {"one", "two", "three"};
var iterator = Arrays.asList(strings).iterator();
iterator.forEachRemaining(IO::println);
// > one
// > two
// > three
```

```java
var ints = new int[] {1, 2, 3};
var iterator = Arrays.asList(ints).iterator();
iterator.forEachRemaining(IO::println);
// > [I@1c20c684
```

```java
var ints = new int[] {1, 2, 3};
var iterator = Arrays.stream(ints).toList().iterator();
iterator.forEachRemaining(IO::println);
// > 1
// > 2
// > 3
```

```java
var ints = new int[] {1, 2, 3};
var spliterator = Spliterators.spliterator(ints, 0);
var iterator = Spliterators.iterator(spliterator);
IntConsumer consumer = IO::println;
iterator.forEachRemaining(consumer);
```

One last word; This second pattern has one more advantage. The iterator you get is of type Primitive Iterator that extends Iterator, and with specialized methods that return your primitive elements without boxing them. Neat.
</details>

## 412. What is the difference between Closeable and AutoCloseable?
<details>
  <summary>Short Answer</summary>
They are not the same.
</details>
<details>
  <summary>Less Short Answer</summary>

Closeable is an interface that extends the AutoCloseable interface. They both define a `close()` method, but that does not throw the same exception. `Closeable.close()` throws an IOException, so it's an interface dedicated for IO resources where AutoCloseable throws a more general exception. Whether your class implement Closeable or AutoCloseable, you can use it in a try-with-resources statement. The cost is very low, you just need to implement a `close()` method.

```java
interface AutoCloseable {
    void close() throws Exception;
}
interface Closeable extends AutoCloseable {
    void close() throws Exception;
}
```

One last word; This try-with-resources statement can be used by many classes, even not directly related to resources that need to be closed. That is the case for streams that can be opened on lists, but also on files.
</details>

## 413. What is the retention policy?
<details>
  <summary>Short Answer</summary>
An enumeration.
</details>
<details>
  <summary>Less Short Answer</summary>

This has to do with annotations. You know that you can add annotations on the different elements of a class in Java and check for the presence of these annotations using the Reflection API. This is the most common use case. You can define an annotation by creating an interface with this `@` symbol in front of it and you can then add this annotation on this declaration telling when you want to use this annotation. There are three values you can give. The first one is SOURCE. This is for annotation that can be used by the compiler. The second one is CLASS. This is for annotations used when the JVM loads your class. And the third one is RUNTIME. And this is for the annotation that you want to use in your application.

```java
// Possible values: SOURCE, CLASS, RUNTIME
@Retention(RetentionPolicy.SOURCE)
public @interface SuppressWarnings {
    String[] value();
}

enum RetentionPolicy {
    SOURCE, CLASS, RUNTIME
}
```

One last word; Be careful because the default value is CLASS. Meaning that if you forget to add a retention policy, when you create your annotation, you will not be able to read it at runtime in your application.
</details>

## 414. What is NaN?
<details>
  <summary>Short Answer</summary>
Not a Number.
</details>
<details>
  <summary>Less Short Answer</summary>

Yes, NaN stands for Not a Number. And it has to do with floating point arithmetic. Floating point arithmetic is not specified by the Java language, but by the IEEE 754 standard, which has many evolutions. It specifies how floating point numbers, like float and double, are encoded and how you can apply arithmetics and trigonometric operations on them. It also defines elements that are not really numbers, like POSITIVE_INFINITY and NEGATIVE_INFINITY, that are the result of the division by zero of any non-null number, or MIN_VALUE, which is the smallest positive floating point number. And it is also the result of any number divided by INFINITY. And then there is the pathological case of zero divided by zero, which is undefined. In this standard, the choice has been made to say that the result of zero divided by zero is not a number, thus NaN.

```java
class Float {
    public static final Float NaN;
}
class Double {
    public static final Double NaN;
}

var f1 = 0f;
var f2 = 0f;
var f3 = f1 / f2;
IO.println("f3: " + f3);
// > NaN
IO.println("f3 == NaN? " + (f3 == NaN));
// > false
IO.println("f3 == NaN? " + Float.isNaN(f3));
// > true
```

One last word; There is a NaN for both types, float and double. And there is one tricky rule you need to keep in mind. NaN cannot be equal to anything, including itself. So if you want to check if a number is NaN, you need to use the `Float.isNaN()` or `Double.isNaN()` factory method.
</details>

## 415. How can you create a constant?
<details>
  <summary>Short Answer</summary>
We can always create a `public static final` field for your constant.
</details>
<details>
  <summary>Less Short Answer</summary>

Creating a constant may be trickier than what it seems. First, a constant may be costly to create. Creating a logger, for instance, may require the reading of a configuration file, so we are talking hundreds of milliseconds there. So maybe you want a constant to be created only when you need it in a lazy way. Second, if you have several constants declared in that way in the same class, you need to keep in mind that they all will be initialized at once. You cannot initialize one `public static` field of a given class without initializing all of them. And third, you also need to keep in mind that you may have some race conditions in the initialization of a constant. Two threads may be initializing them concurrently. You will find many tricks here and there to overcome these issues, but in the end, the only reliable solution is to create one constant per class, or one class per constant, which is not great if you have many constants to manage in your application.

```java
class Math {
    public static final double PI = 3.141592653589793;
}
```
```java
class DBService {
    // may read a config file
    public static final Logger log = Logger.getLogger(DBService.class);
}
```
```java
class DBService {
    // may read a config file
    public static final Logger log = Logger.getLogger(DBService.class);
}
```
```java
class DBService {
    // initializing this one...
    public static final Logger log1 = Logger.getLogger(...);
    // also initializing this one
    public static final Logger log2 = Logger.getLogger(...);
}
```
```java
class DBService {
    public static class Log1 {
        public static final Logger log1 = Logger.getLogger(...);
    }
    public static class Log1 {
        public static final Logger log2 = Logger.getLogger(...);
    }
}
```

One last word; There is a new API exactly for this coming to the JDK that you can try as a preview feature. It gives you lazy initialization and thread safety, and it is called the `Lazy Constant` API, but that will be for another time.
</details>

## 416. What is a split package?
<details>
  <summary>Short Answer</summary>
A dirty trick you should avoid using.
</details>
<details>
  <summary>Less Short Answer</summary>

It consists in having classes from the same package in different JARs of your application. And it turns out that the Java Module System forbids that. Each package should live in a single JAR. Why is that? Well, it comes from the fact that being able to add a class in a package from a different jar would give this class access to all the protected and package private members of that class. And it does create a breach by giving you access to elements that are not exported by this module. One of the rules of the Java Module System is to consider a package to be owned by your module. So split packages are forbidden.

```java
module org.paumard.DBService {
    exports org.paumard.dbservice;
}
module org.paumard.DBModel {
    exports org.paumard.dbmodel;
    // this is forbidden!
    exports org.paumard.dbservice;
}
```

One last word; You may be thinking, Who cares? No one uses the Java Module System. Well, the JDK itself uses it, and using it for your application will make it easier to maintain. Maybe something worth looking into.
</details>

## 417. What is a Period?
<details>
  <summary>Short Answer</summary>
A class.
</details>
<details>
  <summary>Less Short Answer</summary>

A class from the Date and Time API. A period is a non-modifiable class defined on three fields, days, months, and years, which values are fixed when your instance is constructed. It has some getter methods that are just that, they give you the value of the fields. So, if you create a Period on 60 days and get the months field, you will get zero.>> And this Period will be different from a Period created on two months. You can add a Period to a date using the Date and Time API. And in that case, the API will compute the exact number of days there are in these two months since this number may vary along the year.

```java
var p1 = Period.ofDays(12);
var p2 = Period.ofMonths(3);
var p3 = Period.ofYears(8);
var p4 = Period.of(5, 3, 8);
p1.getDays();
// > 12
p2.getDays(); // no conversion!
// > 0
var now = LocalDate.now();
// This is a LocalDate
LocalDate in3Months = (LocalDate)p2.addTo(now);
```

One last word; The Period class is a value-based class, meaning that with Valhalla, it can be treated as values. So, avoid using equal equal(==) to compare Periods or use instances of this class for synchronization. And yes, why would you do that?
</details>

## 417. What is a compare-and-set?
<details>
  <summary>Short Answer</summary>
An atomic operation.
</details>
<details>
  <summary>Less Short Answer</summary>

It is an operation offered by the Atomic classes like AtomicInteger or AtomicReference and it has to do with concurrency. Suppose you need to update a counter that is accessed concurrently. A simple and safe solution would be to increment this counter in a synchronized block. But if concurrency is low on this counter, synchronization may be too expensive. An alternative is to use an AtomicInteger that performs this incrementation if the value of the counter is the value expected by your thread. And if that's the case, it means that no other thread touched your counter and performing this incrementation becomes cheaper. In case the value is not the one expected, then your thread needs to refresh it and tries the incrementation again. And there are also many more ways of updating and getting the current value held by your atomic object.

```java
var atomicInteger = new AtomicInteger(12);
// if the current value is 12 then set is to 13
boolean updated = atomicInteger.compareAndSet(12, 13);
// atomically decrement and return the new value
var newValue = atomicInteger.decrementAndGet();
// atomically add and return the new value
var newValue = atomicInteger.addAndGet(5);
// atomically accumulate and return the new value
var newValue = atomicInteger.accumulateAndGet(3, Integer::sum);
```

One last word; Do not use AtomicIntegers to create mutable boxes of integers or other things in a non-concurrent environment because that would be a terrible overhead for your application. You can use anonymous classes for that and non-genotable types, which is much better.
</details>