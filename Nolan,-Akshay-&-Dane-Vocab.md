Nolan 1-15
Akshay 16-33
1. Casting, specifically for Division

When looking at division in Java, the difference when casting and not using casting is pretty large. To illustrate, when we do not cast the result of division, we will get a non-exact answer - meaning that Java will simply return the closest integer. This is because in Java, the result of division (/) is always an Integer, and is therefore a whole number. On the contrary, when we cast the result to a Double, Java will return the exact answer. See below for functionality. 

![](https://media.discordapp.net/attachments/692775247749054605/934994831862820954/Screen_Shot_2022-01-23_at_6.15.15_PM.png?width=316&height=115)

2. Casting, specifically for Truncating or Rounding

To round any numerical value we can use either Truncate or Round, which are both built in Java methods found in the Math class. 
Rounding is used to round a decimal value to either the next highest whole number or the next smallest whole number. A decimal > than .5 gets rounded up, anything less is rounded down. Furthermore, the Truncate method simply removes the next decimal value. See screenshot below for example.

![](https://media.discordapp.net/attachments/692775247749054605/934996134957555772/Screen_Shot_2022-01-23_at_6.20.05_PM.png?width=315&height=99)

3. Wrapper Classes, why wrap int, double

Without wrapper classes, Java would not work properly. In simple terms, the most widely used primitive objects (e.g. byte, boolean, etc) can only work properly if we use wrapper classes, which not only contain more methods (like toString, which we have used), but are able to be used in specific items that do not allow primitive objects and require objects (like an ArrayList)

![](https://cdn.discordapp.com/attachments/692775247749054605/934997503345049631/Screen_Shot_2022-01-23_at_6.25.59_PM.png)

4. Concatenation, rules on mixed type Concatenation

When combining Strings in Java, one must understand concatenation, which in layman's terms is the rules on combining Strings, or in some cases the joining of integers or other objects in a String. We must understand that when forming a String, if we are combining two ints to form a String, they are **not** just added together - instead, they are combined, or "put together" See below for example

![](https://cdn.discordapp.com/attachments/692775247749054605/934999047159291944/Screen_Shot_2022-01-23_at_6.32.09_PM.png)

5. Math class, specifically Random usage

The inbuilt Java math class is one of the most widely used classes in the Java, since it has dozens of uses like random, sqrts, calculating and converting logarithms, etc. See below for a sample on using the Math.random() method.

![](https://cdn.discordapp.com/attachments/692775247749054605/935000413940355132/Screen_Shot_2022-01-23_at_6.37.32_PM.png)

6. Compound Boolean Expression

Another very widely used Java feature is compound boolean expressions, which are mainly used in deciding statements such as if statements, while/do-while, etc. See below for sample

![](https://cdn.discordapp.com/attachments/692775247749054605/935001790812938360/Screen_Shot_2022-01-23_at_6.43.08_PM.png)

7. Truth Tables

Truth Tables are visually and programmatically similar to compound boolean expressions in the aspect that they use multi-conditional logic such as AND (&&) or OR (||) in deciding statements. See the below truth table for sample, in which each conditional option is shown through each row/column.

![](https://i.pinimg.com/originals/ce/43/b7/ce43b76b06f2e3e515d779950dc3c2a2.gif)

8. De Morgan's Law

DeMorgan's Law is one of the few yet crucial laws one must know for the APCSA exam as it is tested every single year both in MC and FRQ. The law describes how Java and programmers should deal with complex compound boolean expressions. Essentially, De Morgan designed the following conditions that MUST be met when we have something that has both AND (&&) as well as OR (&&), OR both of the same condition which makes it complex:
* ">" goes to "<="
* "<" goes to ">="
* "<=" goes to ">"
* ">=" goes to "<"
* "==" goes to "!="
* "!=" becomes "=="

not (A or B) = (not A) and (not B)
not (A and B) = (not A) or (not B),

9. Comparing Numbers

Comparing numbers are very simple yet fundamental to the Java language. When comparing, Java either returns 1 or 0 (true or false). Not just limited to single object, we can compare ints & doubles along with int/int and double/double. See below for sample.

![](https://cdn.discordapp.com/attachments/692775247749054605/935001790812938360/Screen_Shot_2022-01-23_at_6.43.08_PM.png)

10. Comparing Strings

Contrasted to comparing numbers/objects, comparing strings is very special. This is by far one of the most missed concepts by CS students, specifically those in APCSP/APCSA. To compare strings, we must use string1.equals(string2);, rather than ==. This is because == checks for matching, identical **objects**. For example, obj1==obj1 will return true since they are both the same EXACT object, but ob1!=obj2, since they are different objects even if they have the same value. See below for sample.

![](https://cdn.discordapp.com/attachments/692775247749054605/935008589922328596/Screen_Shot_2022-01-23_at_7.10.09_PM.png)

11. Comparing Objects

Comparing objects in Java is objectively similar to comparing Strings in the fact that they require the special usage of .equals() whilst checking for an identical value, rather than checking if the two objects are distinctively equal (exact same object, which is highly unlikely and ineffective nevertheless).

![](https://cdn.discordapp.com/attachments/692775247749054605/935009457644134500/Screen_Shot_2022-01-23_at_7.13.23_PM.png)

12. for loop, enhanced for loop

A traditional for loop, or just a for loop, is utilized to iterate through an array, arraylist, or even just repeat a set of code a certain amount of times (e.g. counting to 10 or counting down for 10->0). An enhanced for loop is utilized to provide a concise iteration through an array. See below. 

![](https://cdn.discordapp.com/attachments/692775247749054605/935010727377403934/Screen_Shot_2022-01-23_at_7.18.35_PM.png)

13. while loop versus do while loop

A while loop runs code over and over again whilst that condition still applies. For example, if we're using a while loop while an integer is < 100, that block of code will repeat indefinitely until that same integer is > 100. On the contrary, a do-while loop simply runs the code **before** checking any condition, meaning that even if an integer is > 100, the code will still run.

![](https://cdn.discordapp.com/attachments/692775247749054605/935012007885824010/Screen_Shot_2022-01-23_at_7.23.43_PM.png)

14. nested loops

In Java, nested loops are utilized when we need to loop via a multidimensional array or a matrix. See below for example.

![](https://cdn.discordapp.com/attachments/692775247749054605/935013121960075294/Screen_Shot_2022-01-23_at_7.28.08_PM.png)

15. Big O notation (Hash map, Binary Search, Single loop, Nested Loop)

Big O notation alludes to how computer scientists classify different algorithms and compiling time-speeds like binary search, nested/single loops, etc. It is used to compare how different algorithms perform and how fast they run. Essentially, Big O notation examines the complexity of a Java function and as it approaches a certain value or, in this case, the end of the algorithm. Calculating the O(n), or Big O, requires methods of calculus. The table below gives a good classification of different Big O notations.

![](https://www.freecodecamp.org/news/content/images/2020/03/31781165-723a053c-b500-11e7-937c-7b33db281efe.png)

16. Creating a Class, describe Naming Conventions

Let's go step through step with creating a class:

We start with 
```java
public Class Main {
    int num;	

    public static void main(String[] args) {
    	Main mainObject = new Main();
    }

}
```

`public` signifies that the items in this class are accessible from other classes
`Main` is the name given to the class. The file name must be named the same as the class (Main.java)
`main` is the method executed by default

17. Constructor, describe why there is no return

```java
public Class Main {
	int num;	

	public Main(int startNumber) {
		num = startNumber;
	}

	public static void main(String[] args) {
		Main mainObject = new Main(10);
	}
}
```
- Helps "construct" the class, grabs the arguments passed and does whatever you specify with it. 
- Here we pass the parameter `startNumber` from our instantiation to `num` 
- Now our `mainObject` has a `num` value to use whenever
- There is no return needed for the constructor, it isn't a method, just used to instantiate and setup a class. 

18. Accessor methods, relationship to getter

```java
public Class Main {
	private int num;	

	// constructor
	public Main(int startNumber) {
		num = startNumber;
	}

	public int getNum() {
		return num;
	}

	public static void main(String[] args) {
		Main mainObject = new Main();
	}
}
```

Accessor methods (also referred to as getter methods) like `getNum()` are used to access (or get) variables from other places in the codebase. Usually a good practice to keep your variables `private` and use Accessor methods to access them whenever you need to. 

19. Mutator methods, relationship to the setter, describe void return type
```java
public Class Main {
	private int num;	

	// constructor
	public Main(int startNumber) {
		num = startNumber;
	}

	public int getNum() {
		return num;
	}

	public int setNum(newNumber) {
		num = newNumber
	}

	public static void main(String[] args) {
		Main mainObject = new Main();
	}
}
```
Mutator methods (also referred to as setter methods) like `setNum()` are used to access (or set) variables from other places in the codebase. Usually a good practice to keep your variables `private` and use Mutator methods to access them whenever you need to. 

20. Static variables, Class variables

```java
public Class Main {
	private static int num;	

	// constructor
	public Main(int startNumber) {
		num = startNumber;
	}

	public int getNum() {
		return num;
	}

	public int setNum(newNumber) {
		num = newNumber
	}

	public static void main(String[] args) {
		Main mainObject = new Main();
	}
}
```
- static variables (also referred to as class variables) are shared by all objects of that class, so if I create two objects and change `num` in the second object, that `num` value will change across all objects 


21. Static methods, Class methods

```java
public Class Main {
	private int num;	

	// constructor
	public Main(int startNumber) {
		num = startNumber;
	}

	public static int getNum() {
		return num;
	}

	public int setNum(newNumber) {
		num = newNumber
	}

	public static void main(String[] args) {
		Main.getNum();
	}
}
```

An object does not need to be created in order to call the static methods

22. this Keyword

```java
public Class Main {
	private int num;	

	public Main(int num) {
		this.num = num;
	}

	public int getNum() {
		return num;
	}

	public int setNum(newNumber) {
		num = newNumber
	}

	public static void main(String[] args) {
		Main mainObject = new Main();
	}
}
```
Refers to the variable in the class, so that you are not setting the input variable to itself. 


23. main method, tester methods

```java
public Class Main {
	private int num;	

	public Main(int num) {
		this.num = num;
	}

	public int getNum() {
		return num;
	}

	public int setNum(newNumber) {
		num = newNumber
	}

	public static void main(String[] args) {
		Main mainObject = new Main();
	}
}
```
The main method is where a program always starts.

24. Inheritance, extends
```java
class Carti extends Artist {
```
Allows you to inherit methods and attributes from other classes using the `extend` keyword. 

25. Subclass constructor, super Keyword

```java
super.getNum();
```
Super is used to refer to methods and attributes in a parent class.

26. Overloading a method, same name different parameters

```java
public class Area {
    public double area(double s) {
        double area = s * s;
        return area;
    }

    public double area(double l, double b) {
        double area = l * b;
        return area;
    }
}
```

Methods with different parameters, but same method names.

27. Overriding a method, same signature of a method

```java
// Base Class
class Human {
    public void a() {
        System.out.println("Human's a()");
    }
}
  
// Inherited class
class John extends Human {
    @Override
    public void a() {
        System.out.println("John's a()");
    }
}
```
Methods that do different things, but must have the same return type and parameters. 

28. Abstract Class, Abstract Method

```java
abstract class Human {
  public abstract void humanYell();
}

class Soham extends Human {
  public void humanYell() {
    System.out.println("AAUAHHHHH");
  }
}
```
Can create a skeleton of a class without any content, make subclasses to add content to a pre-existing skeleton. 

29. Object superclass methods: toString(), compare(), clone()

```java
public Class Main {
	private int num;	

	public Main(int num) {
		this.num = num;
	}

	public int getNum() {
		return num;
	}

	public int setNum(newNumber) {
		num = newNumber
	}

	public static void main(String[] args) {
		Main mainObject = new Main();
		mainObject.toString();
	}
}
```
Object superclass methods are all inherited from the main Java Object class, however, these can be overridden and changed to fit our own uses.

```java
public Class Main {
	private int num;	

	public Main(int num) {
		this.num = num;
	}

	public int getNum() {
		return num;
	}

	public int setNum(newNumber) {
		num = newNumber
	}

	public String toString() {
		System.out.println(num + "hello ");
	}

	public static void main(String[] args) {
		Main mainObject = new Main();
		mainObject.toString();
	}
}
```

30. Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();

Types become determined during the runtime of the program. Kind of like dynamic typing in Python or Javascript.

```java
Color blue = new Tiger();
```

31. Polymorphism: any of overloading, overriding, late binding

Different forms or versions of original/parent classes. An example is inheriting some things from our abstracted class and then changing it. 

```java
class Animal {
  public void animalSound() {
    System.out.println("The animal makes a sound");
  }
}

class Pig extends Animal {
  public void animalSound() {
    System.out.println("The pig says: wee wee");
  }
}

class Dog extends Animal {
  public void animalSound() {
    System.out.println("The dog says: bow wow");
  }
}
```

32. Web API, REST, FETCH, Async, Request, Response

Web APIs are Application Programming Interfaces available on the internet, usually, applications will query these APIs asking for specific information. For example, a COVID-19 tracker may utilize Web APIs built by departments of health of various countries. 

REST is an online open web standard that programs that communicate on the web must use. This mainly deals with the HTTP protocol. GET and POST are the two most popular request types in HTTP.

```
GET https://us.covid-response.gov/web/api/cases?state=california?date=01242022
```

33. CRUD

Create, read, update, delete. 

These are the four main operations used in "persistent storage". Examples of persistent storage applications are software such as MongoDB, MySQL, and Redis.  

```SQL
UPDATE Grades
SET SeedScore = 12/5;
WHERE Name = 'Akshay';
```