# Chris Arch Vocab Page
## Chris
### Casting, specifically for Division
### Casting, specifically for Truncating or Rounding
### Wrapper Classes, why wrap int, double
### Concatenation, rules on mixed type Concatenation
### Math class, specifically Random usage
### Compound Boolean Expression
### Truth Tables
### De Morgan's Law
### Comparing Numbers
### Comparing Strings
### Comparing Objects
### for loop, enhanced for loop
### while loop versus do while loop
### nested loops
### Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
### Creating a Class, describe Naming Conventions
### Constructor, describe why there is no return

## Arch

### Accessor methods, relationship to getter
Accessor methods are getters, allowing an outside class to receive/read the value of a variable within the class. Since we intend to send data to a different class, the accessor method should have a return type of whatever data type we are returning, for example String, int, boolean, etc.

### Mutator methods, relationship to setter, describe void return type
Mutator methods are setters, receiving an argument from an outside class and sets one of its own variables to the parameter received. Since the outside class isn't intended to receive any data back, the method should be of the void return type.

### Static variables, Class variables
Static variables is a synonym with Class variable. They are the same as any other variable, except for the fact that Objects that use the variable don't get their own separate copy. In other words, static variables only have one instance of themselves, changing it using one object and then changing it with another will modify the only existing one. This is best shown in the PasswordGenerator.java FRQ.

### Static methods, Class methods
Static methods is a synonym with Class methods. They can't be called by Objects, instead requiring the class to call them. An example would be:
```
MainClass.staticMethod();
```
instead of what you'd normally do, which is:
```
NotMainClass myObj = new NotMainClass();
myObj.regularMethod();
```

### this Keyword
The "this" keyword can be put at the front of the variable to signify that it is not a local variable, but a variable that already belongs to the class. This can allow for an easier to read constructor, setting the parameters received to the "this" class variable. So instead of:
```
int x;
public Main(int y) {
    x = y;
}
```
we can use:
```
int x; // this variable is referred to as "this.x" in the constructor
public Main(int x) {
    this.x = x;
}
```

### main method, tester methods
The main method is where code starts running.
```
public static void main(String[] args) {
    // code goes here :)
}
```
The tester method is used to test the class individually, purpose being to test the individual classes for functionality or errors. It normally works by creating an object and then using the object to call the methods inside of the Class. I believe it also uses the syntax of a normal main class?

### Inheritance, extends
Class inheritance is used when desiring to use code from a different class.

### Subclass constructor, super Keyword
This keyword is often used to... not be confused by methods of the same name. Let's suppose you've got a Class called uh... cat. And it inherits things from a parent class called Animal. If they both have a method with the name of makeNoise(), and for some reason you wanted to use the Animal class' makeNoise() function, you'd use the super keyword.

### Overloading a method, same name different parameters
Two methods with the same name but different parameters. You'll call whichever method matches the arguments you've provided. Example:
```
public void overMethod(a, b) {
    c = a + b
    System.out.println(c)
}
public void overMethod(a) {
    c = a
    System.out.println(c)
}
```
Providing two parameters will call the first function while only providing one parameter will call the second function.

### Overriding a method, same signature of a method
Going back to the Cat/Animal class methods, if Animal has a method called makeNoise() and we don't want to use that function, we can create our own makeNoise() method in the Cat class in order to use that one instead.

### Abstract Class, Abstract Method
Abstract Class, a class that can't be called to run on its own. It is instead used as kind of a blueprint for other classes, with classes inheriting from it if they wish to use it as a template.

### Object superclass methods: toString(), compare(), clone()
These are methods that exist in the default Java Library that can be used to modify reference types instead of the default ==, =, +=, <= signs that are used to modify primitive types.

### Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
[ Incomplete ]

### Polymorphism: any of overloading, overriding, late binding
[ Incomplete ]

### Web API, REST, FETCH, Async, Request, Response
* Web API - Application Programming Interface, a framework or concept that provides REST functionalities across the web, supported by many programming languages.
* REST - Representational state transfer, the transferal of data across HTTP using a client/server model.
* FETCH - Getting data from somewhere.
* Async - Retrieving data without requiring a website refresh or reload.
* Request - Asking for data.
* Response - The data received after a request.

### CRUD
Create, Read, Update, and Delete. A database should use all of these to be considered... well, a database.