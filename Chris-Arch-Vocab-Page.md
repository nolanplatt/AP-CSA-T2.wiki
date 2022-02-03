# Chris Arch Vocab Page

### Casting, specifically for Division
If an integer is divided and the end result is a float or double, the decimal value will be truncated (rounded down, but not technically).
```
int a = 5;
int b = 2;
System.out.println(a/b);
// Prints 2

System.out.println( (double)a/b );
// Prints 2.5

double c = 2.0;
System.out.println(a/c);
// Prints 2.5
```

### Casting, specifically for Truncating or Rounding
By default without casting, the value is truncated. You'll need to use the Math.round() function in order to round an integer value.
```
double a = 2.7;

System.out.println(a);
// Prints 2.7

System.out.println( (int)a );
// Prints 2

System.out.println( Math.round(a) );
// Prints 3
```

### Wrapper Classes, why wrap int, double
Wrapper Classes is the reference type version of the primitive type. So int's wrapper class is Integer, and double's wrapper class is Double.
```
String one = "1";
System.out.println(one + 2);
// Prints 12, this value gets concat'd instead of added.

int one = Integer.parseInt("1");
System.out.println(one + 2);
// Prints 3
```

### Concatenation, rules on mixed type Concatenation
```
String a = "con";
c = a.concat("cat");
System.out.println(c);
// Prints "concat", uncommonly used.

String a = "con";
String c = "cat";
System.out.println(a + c);
// Prints "concat"
```
Either code segments will print out "concat" because "con" and "cat" were concatenated together.

### Math class, specifically Random usage
Math.random() chooses a random value between 0 and 1 (including decimals!). So, truncating it by casting it to an int will always give the value 0. If we multiply the truncated statement, it'll give us a random value between 0 and whatever value we multiplied it by. So in the end, (int)Math.random() * 8 will choose a random value between 0 and 8.
```
// If we wish to print out a random value between 8 and 12:
Math.random()
// will print out a double between 0 and 0.999999
(int) Math.random()
// will print out an int between 0 and 0 (truncated from 1).
(int) Math.random() * 5
// will print out an int between 0 and 4 (truncated from 5).
(int) Math.random() * 5 + 8
// will print out an int between 8 and 12 (truncated from 13).
```

### Compound Boolean Expression
```
if ((myFaceLooksGood == true) && (myIQ >= 100)) {
    System.out.println("Bill Gates");
}
```
The && is an AND operator, and the if statement will only execute if both conditions are true. There is also an || OR operator.

### Truth Tables
![](https://www.researchgate.net/profile/Sarah-N-Chowdhury/publication/299612565/figure/tbl1/AS:668948068593682@1536501056879/Basic-Quaternary-Multi-Input-Operators-Truth-Table.png)

### De Morgan's Law

        if (oversixfoot && looksfit){
            System.out.println("You are like Allen (100% chance)");
        }
        else if (!(oversixfoot || !looksfit)){
            System.out.println("You are Charlie (0% chance)");
        }
        else if (oversixfoot || looksfit){
            System.out.println("You have a 50% chance");
        }

### Comparing Numbers
==
```
if (4 == 4) {
  System.out.println("4 is indeed 4.");
}
```

### Comparing Strings
.toString() or .compare()
```
int a = 4;
a.toString();
System.out.println(a + 5);
// Prints out 45
```

### Comparing Objects
.equals()
It also applies to other reference types like String.
```
if ("4".equals("4")) {
  System.out.println("'4' is indeed '4'.");
}
```

### for loop, enhanced for loop
```
    int index=0;
    for (String word : words) {

      // checks to see if suffix of word contains "ing"
        if (word.endsWith("ing")){
          // if word contains "ing" then prints that word
          System.out.println(String.valueOf(index++)+": "+word);
        }
    }
```

### while loop versus do while loop
A while loop runs something as long as its condition is true, and doesn't run once the condition becomes false. A do while loop runs its code first, then checks the condition to see if it should run again. Basically, while loop runs if condition is true - do while loop runs once first, then keeps running if condition is true.
```
        while (i < j) {

            // If there is a mismatch
            if (word.charAt(i) != word.charAt(j))
                super.setData("False");
            else super.setData("True");

            // Increment first pointer and
            // decrement the other
            i++;
            j--;
        }
```

### Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
* 1 is extremely good. No matter how much data there is, the runtime never increases. A HashMap has efficiency O(1) upon a successful run.
* sqrt(n) is very good. Runtime increases at the start, but more data doesn't affect the runtime that much (only increases a little). A Binary Search has efficiency sqrt(n).
* n is linear. The amount of data processed corresponds to runtime. It's like a single loop.
* n^2 is exponential. The amount of data causes the runtime to increase exponentially. It's like a nested loop.
* 2n^2 is complete garbage. Sometimes it's the only way though...

### Creating a Class, describe Naming Conventions
```
public class NameOfClass {
    // variables and functions go here.
}
```

### Constructor, describe why there is no return
```
public void NameOfClass(a, b) {
    this.a = a
    this.b = b
}
```
There is no return because the constructor is used to initialize the objects, providing the necessary variable values from outside the class.

### Accessor methods, relationship to getter
Accessor methods are getters, allowing an outside class to receive/read the value of a variable within the class. Since we intend to send data to a different class, the accessor method should have a return type of whatever data type we are returning, for example String, int, boolean, etc.
```
private String arch = "huang";

public String getArch() {
  return arch;
}
```

### Mutator methods, relationship to setter, describe void return type
Mutator methods are setters, receiving an argument from an outside class and sets one of its own variables to the parameter received. Since the outside class isn't intended to receive any data back, the method should be of the void return type.
```
private String arch = "huang";

public void setArch(String input) {
  arch = input;
}
```

### Static variables, Class variables
Static variables is a synonym with Class variable. They are the same as any other variable, except for the fact that Objects that use the variable don't get their own separate copy. In other words, static variables only have one instance of themselves, changing it using one object and then changing it with another will modify the only existing one. This is best shown in the PasswordGenerator.java FRQ.
```
class Arch {
  private static String arch = "huang";

  public void setArch(String input) {
    arch = input;
  }

  public String getArch() {
    return arch;
  }
}

class Main {
  private static void String(args[]) {
    Arch objectOne = new Arch();
    Arch objectTwo = new Arch();
    objectOne.setArch("e");
    objectTwo.setArch("h");
    System.out.println(objectOne.getArch);
    // Also Prints "h" even though objectOne setArch to be "e" earlier. It would print "e" if the variable wasn't static.
    System.out.println(objectTwo.getArch);
    // Prints "h"
  }
}
```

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
```
class Cat extends Animal {

}
```

### Subclass constructor, super Keyword
This keyword is often used to... not be confused by methods of the same name. Let's suppose you've got a Class called uh... cat. And it inherits things from a parent class called Animal. If they both have a method with the name of makeNoise(), and for some reason you wanted to use the Animal class' makeNoise() function, you'd use the super keyword.
```
public class Book {
  private String title;
  private String author;

  public Book(String t, String a) {
    title = t;
    author = a;
  }

  public void printBookInfo() {
    System.out.println(title + ", written by " + author);
  }
}
```
```
public class PictureBook extends Book {
  private String illustrator;

  public PictureBook(String t, String a, String illustrator) {
    title = t;
    author = a;
    this.illustrator = illustrator;
  }

  public void super printBookInfo() {
    System.out.println(title + ", written by " + author + " and illustrated by " + illustrator);
  }
}
```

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

Overrides the parent class of _Pal and uses the method listed to return the whether a word is a palindrome with boolean outputs(true or false)
```
public class Pal_String_Reverse extends _Pal {
    public Pal_String_Reverse(String word) {
        super(word);
    }

    @Override
    protected void init() {
        super.name = "String Reverse Loop";
        // creates empty builder, capacity 16
        StringBuilder sb = new StringBuilder(word);
        // reverse it
        sb.reverse();
        // return string representation of the word
        String rev = sb.toString();

        // if the word is a palindrome then return true, otherwise don't
        if (word.equals(rev)) {
            super.setData("True");
        }
        else {
            super.setData("False");
        }
    }
```


### Abstract Class, Abstract Method
Abstract Class, a class that can't be called to run on its own. It is instead used as kind of a blueprint for other classes, with classes inheriting from it if they wish to use it as a template.
```
public abstract class _Pal {
    String word;
    private String TOrF;
    String name;
    ArrayList<String> list;

    public _Pal(String word) {
        this.word = word;
        this.list = new ArrayList<>();
    }

    public _Pal() {
        this("level");
    }


    protected abstract void init();


    public void setData(String results) {
        list.add(results);
        TOrF = results;
    }

    public static void main(String[] args) {
        PalFor.main(null);
        PalRecurse.main(null);
        PalWhile.main(null);
        Pal_String_Reverse.main(null);
    }
}
```

### Object superclass methods: toString(), compare(), clone()
These are methods that exist in the default Java Library that can be used to modify reference types instead of the default ==, =, +=, <= signs that are used to modify primitive types.
```
int a = 4;
a.toString();
System.out.println(a + 5);
// Prints out 45
```

### Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
Apparently late binding is when the compiler doesn't have access to a superclass object, and thus can't compile it before running the code. Therefore, when the code needs to run, it gets "late binded" by the superclass object? Yeah not too sure on this one...
```
Animal a = new Chicken();
Animal b = new Goat();
```

### Polymorphism: any of overloading, overriding, late binding
Polymorphism - Using overloading and overriding through the inheritance of classes.
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAARMAAAC3CAMAAAAGjUrGAAABUFBMVEX////99erh7v7/+u7/+O2Kf3XYzsD37+S4sqyuqKEAAACwpJTq9/////Q4GAAAFkTl8/9BVnTr7O6NlZ/FwbwAE0OhlIRJMg8AADcTMFGcnJwAADOxsbEAG0EAADUAGUEAACwAADAAJEf///jLztMlOVZLWG0AAClWYnUtQVwAF0Gip7AADTvZ2t7u7/C3vMPf2M58hJFjbX5BUGiaoKtpaWnT09M9PT3979pPTEkGJ0i1ucCprrZhanx1fozy//+BgYEXFxeemZL97NIzMi9OU1goKy2Gj5h4gIhgZm1PY36SkpJeXl4eHh6srKxCQkK0mYX97tT43cpKJwBoZGCMiIEAAB/G0t/O2ukZGR5IS1G4xNHk5eJYXmOPiYw1OkBLQDMtIhXIvrEgDAD75N1wXFcmGQZbVU6qlI6+sp+2moExAAB8aVU7ODR3dG2JeWakKCU6AAAUpElEQVR4nO2d+0Pa2LbHE5Jmh11zysFML5byCsg7sBF8IJRKiqinUmZ6yehUO84w3suducfc//+3u3YCirzk1dFKvkNjyGPttT9Ze+1HPB6GsWXLli1btmzZsrWyiie2JpyNvMsnUuPPJhKRuQqNJnLdvfzE4heV6tmnCuQevrRfiWR0/MmIJ+CJHZm7cYVar9xjkPV75mOyke6R8Hvzc1mYTqpf8Xk8nlBlttsSvglMKgEl092N+hS/P+mLlfpOZ9Pp+ZhsJntMSqXsXBamk+rxvYuAVObS7Ybv7t7WrBX9kXGbe5nbr3Svx6R7XVfWN3c8EDWtMDROPJFIxacozK1tYOKPZMxdujX3utate6xzvRPWD/PIZmCrW3zmzr0hJ5fBpNdsEkGvyqjBWJQpJ4LBEG277nSwsq5485lsIrQBT0YJRgsboc1Sj0khEQpu3EZYOR+K7W+5oV3tK8FQpsvEC9u84s0w2agnloxHrDg5isVgLxcMuXPBWDbv9ZUzW2kPDYNMZRMKL0AsxGLlSrBciMVKeW+6YjFJ7fccYZj1RCgG9DMDTi6DibIZjUbzl4z7VSDOxJMbGeYoXTmKJj1HTGZDUWLQuBLBkE/ZB6cUJegNKEm3xSTn9eUqAU8XStmTjuc2Xu0DKWUjZ6UTYOKnuIFMxPMqf7SZDKgmEzVJH8WmL84cJRV/MKAoG8H0vh9o59O+HOA5gsuUQPDnciqpeEIexVPoFu/zbVg3rnuVraP4z+qgk8tgsk/zyc8qPD+vr+LzwuMzW3velwAmvnxGBVdUJu7zusEVYJcLpFMmE7fnB3gshaRihfom3MBEkukCsxXY7JmP+5KlUtSXjIM9oO1OJitMJA05lppXX6WzwAQ2uUCSQoBNyZMuQ0byeTLZdGA9Q+3Dgci+b5MyybupIypETBxcSMBp1T3o5DKYKPFSuVymoZ7z+V4V6MHSVjSkKJvAJJmj9UpQ1/xus0EDCnjElEkpvZ/2euExq/SeS08S7s0kwNt3/Uz2/Z5AetPNeH1bjGUrQnNsOe1R11+lGWACrcs8lFHA8FHAn6HNyxOh/5huwcw7X4i2nQr97lHNOKl4FH8ipw45uQwmd90wRKvZI0T96c38hsmEnozTKoIrlMk7qLa3y6ScVvKmVMvQaCZwTZSOVSAI6fdAwsyxDOMJVKKvKiaTDGWStUrLBbwZK+X0mLyi9axYTABrCmBC8XE4tplOB4LqoJNLZeIO+PI+aAgRs3ZR30CceLpxEqHRTZnAjtnFRqw+QPG9o1u4o7/tmDmWCiKcYcygt/pi2hnRSltM/CYTuDdlAqMP/DZOaD1pU+tnAmagiakFJbk+6OQymCib8Xg8ChTyyXxmE8ZiOx5fRS1v9rWdzV7b8eUj2YSvl2OhgylATxuw/Kh40qlIPBBSIdBHMEn5k0c7lSSk0ayfMon4aesEJj7/bZxAaW4flFHaBzdumSTLkVzAX+gxSXaZJKNZYOIvDzq5BCaxdNoas1VC8ITKodARE/f7Y8pGeh8ixwvRHfVCpi94Y8BECcSCHg9k1k0PPPVMNBQKBoMbVrebeef1Br00dOL+jZ556H97uzl6mlYtGwzSLjOh0HBkcv6foZ8OhrLd0iKKNxgKQTIthYIWk/1YzB+iyWjfT5mEYiqz4Y/C2CEU9AZzTGbAycXlTlmKZAop2hJgF1xMlTOlVJnJlFPgFt1jIvQ4PCg1Zabjsnkx4y6nUuod31TKHB9k6Q2WSqm7eQ9cXMpYl9F7tnxmoEdShe4hqzSzKNW6zM1YOTVrnShT8yp1xCxehS1cMejk3ywzxy5JmbRvKmNLag/fTBv+5TEp+L2lh6+C6zzBJ82kslVYmq1cpTJVnGe3tp40E1u2bH0bRXI59eGrVkupYGxoAWNnC/RuddNkpFIZipNszJP0hezw6Ze6XsgrntVlUgrGIkzCm1fj3v7XFTCKV5lU3O/xb0Vg0umlc5e0N84c5b2ejcozb1bmVDav7Pu9Pp9yNyIzmUTTibwSgPPxwEZ3Iryv5GGSnfzbpyh/q3pMUmrc1/cOx2RScJvrTjmmTJdPcsl9JkMnbKW0Z6oh/ncriwldPMrSOOjJZAKT1tw7n6/CZOjydCJJV90iqUpUSZfHG3wGumMS8Qwyiaa9weA+XYB8l8xHAv4Ic5nwh4Le/dVh4u9jElW87rInkHJbi7IRjxL3KTCjTCezGdWzekwqlUI8oGwwhXQyApnVXKhWFCW5TsMn4GZSyWfOpOT1ApM0ZeL1dpl4PWmIB8btSXpjvoD5Pi+XDoQu6fukZCimBPzPm0lk653K5LZy0MNsbVn9TraytVUAAIya26q4t8wFGDhpviuIVLbWYf9bvg63ZcuWLVu2bNmyZcuWLVvLl/JqUf2QeOw6LFs/vF9bVBsPl/J96Yc1x6KymdhMbCY2E1M2k2GNYeKCj8tm0q+zM4fjpDwllNVgcojxuqN6tEah0HBxdYNmNKRVYOJKYYfj3NFYv8i6HGepC5erfH5RhuNnqbNRVFaCyQU+vFhz1HEVFxxXx/j4ff2XL/irK4tP8MUdFLd7hZgAlC/4yNE4fv/lcO18ffdq7err+xI+rx+fH57cMbm8dK0QE4fr/Und0Tha+/r1DBdO6q6rk/cX+Kxa//Ll+JaJ6/LSvTpMXOUmNBiaYw8PSzh1BUzwev2L67ixvn52d9lKMXGcHx2nHI7jsmt93bV+nDqGODk6Onc5UsfHd0wgTi5XiAn0vNaYzfy4XGv1k/eu3uGu3IBEVVeIySCi1MVQH2wxca8sk1HD/Es3RbLCTEbo0uVWVdfl82bimk1uhwrp5HkzcaXWZ9HHX399A1DMhPJsmcwYJ27V0vNmMr9sJubcz0U3kE/UFWey1ltEcZtyqY5u+9nkH7sSS9b0TA7PjlPmaBbYuCGlqL0TqxEnru7g3tUb5YMurlxn1VFLSq6VYOIqVfHVuQMfVx3HuH7uOME4tXZ0vObCZ8MXr0qcnJ9dVI8d+Ooihc9Pvq6dnZ/gtZOCy3U1PO9ZFSauUv2weuLAhfcnuPlL1XVytYsdX1MuVzO7skzWfjlxXFEma0e4dHF2gc+OsON43eWqr+watcNVwFf1Q2Dioqmk4PiCD7Ej9dXlwCOIrAgTh2ttbc3loK93XOYOyHFedRRORnbcq8FklFxn5xfnKxwns8lmYjOxmcyl1Rjbr3yc2L8LOiT/PyfoXz1NuuifS/nTr09J7rHKMJFtvH2wfYC/vM3Qv6Q8/sKV0dta9U2GefsG9nbxmxWq+DjtQIjs0B3KBKLpI9799LgePbIuPzaab7v7FhPGojTfX3L//pV5W6x/vLz9essEzsiH9YOdx/DpcbWzXd2+V+0+JiD3m936p2f+d5TuK/OmOpQ17jMBXR7g4ltmRSQX8a+XQ0eHmNArT7GxAm1IPcCn8qgTo5hARH2q9SedZ6jMp93dN2OyxGgmDO2c6sW3z3XUIp82Dsb/tb6xTBiakBvbI4Pr+9blr2PaTE+TmNCO+xRPAPo96m3twUH7ZCaM2Vk1ns3I/3b4PlEPMmEmJOjvS5Ahm1NlyGmYMFZS+q6754Hh+0RNyQSGuJ+Kte+2e945mKbN9DQ1E2aG4HtieoNrn2ZxexYmjJmkTr+v2TMMyg9mDO8ZmdA7mjMX8mi6PKgezt47zM6Ezp7ru0+ye76/TJr51KyNG75P1DxMGJq0Gqfyk8OC+2JigZ5yTia0UBj5P63u+aDY27v8uMiCx/xMzLklvh+c1cdMNDvYzYTpzttd/HHeGAYbjBOYZPDcftDF7b4H8qnO8OG5jS2oXagKx+8YswxFhnRwykgvNfi5vYgr9xa3628k9pGgfKpBm3n926IjKByRXr42Y24h0XFzt3vewYR/nF+7zmBZLtZfk0XtvK3zwKS5QErpyf1md9dc3D5ocY/DZBvXtnfCErdwlDZf/vlSrC/DJTp7rhZlhv+9zS3H3my6xHh3+0DXXr5cNFKEP15rf7SX4hQVjKNfvP79+nppBmfQjvz27cvXL1q/LVidMPfiD/xfy3uumct257/xC/QokQLiOI69XrDwMIt+x2RJNWhgXK3/1mm1nI+UUaA6YfaaXXAwwPKS839guxSP6P/FdVhiJASeLcXgzOKkMLTb8GLPmGPRNYBdXqiDP9fXiFlm25HFqfXnS1N/Dh4fnBlPtPHnj6aGjEw0efmwV8NuDWiGKcA/Xk6tv378i1bnr8Hj/xgw+b+TjICB7maS/mOA8r8nGvzxYYMv/z3DmsY/wty0QnsQ8+weGjgcHmQy2SRvfh7QIJOX0ph7+L7tJEmvZ2EisVNob49uWMQixO8NnJOGmIw2ufcB7tz7if2MPiOwh8DYuOL4ISbceK/2EDW3R42NNchy34AJFL1nlb4HNbqGas3MBEz89IH9ae/68x78Rz+fx9VhSiZA2HQLKH+2dgaf1zdlYsl6xrRO6K70GZjQ5wkBAmjpv71F48R8VtbWtAj6G5lM0tRMptfUTG714Pknx4QHjbyXH12Xh5iMsTbB6lxMhlsix43eH9TDTBABjcqBvKyNNDyZCQ/22D4qg4B4og9XZh4mHwagcKgtsOTWd308lAeZ8KRYw502x0uwoXQ580Hy8MPZkeDbjEykYqdVRGzPCHFK5jODXd6yKtSHYmUeJnsfPty3odWNDmoQWg7PSWN8n44JTJGcRhgJBInwabOciETES4JMiAh2RWHI8ANMdtvhmiwRMMIJItIbMtsWEUeITHiOiBCTNZaT4eyCTNB9JjzBSOJ4DZxvS8QpUN+d7dGxMkU+4ZyGJOAmagii0zDCuLNdY501DYviqdTSiu2h6J/MpCmjKpGLYh0ZHY0Y9TbR9KakN3SM5KqzqpMap+ta554H88VJf+PhNAOO8xh1Gk4ZO2VgUhQ74shImYrJNjCRpJpA9M6NhAmLERbCLVFsEay1jEHYD7WdBtbCLUO7cVZhUN1uSqzWwkjXw0255QxrwITFmoZJn7tzMAEkP33+PIqJM1wUJYn6rg/7Pj2TliRUgQnBAqkBE1SFmAl3gAmqCoTMHicYtXRoJJhInHwT1g2OMpGaQksL6yYTmQj9GX0OJh9A/Uyg7QiQQTACIC1dkpzgOxn2fWomWsuMk6rQarVMJhi1Gy+qoliUjJYxKxNIJtBedg0D6TcGgNHFugFMDDhBGsaNTqqcVjTudT7zMNmDMOnPKLxYqwFt1BQ5clPUnEVJL54OJ8MpmUBvDB0oz0OHTBBh6Q84hnbb5kEyNPp8oC8mCD4c7ZEhsSJqmVpF9CiPUEsD63D2ntXZmcC84cNn9NO9jGJN0mDDm6NxGBWMGThPO461gHZHbzzfrtUM8+CIAdgDYzbeMmbeaBngzX/wITc3p4i/PbsAE5hKwYQM5qz3zIz9Mh+TwXpz4weCs4/t76zyI8cMMzNB0HCofho/156gJzHfeUgzM9n73JXN5K4CNFXQkJtmxepuiatb3EgmM9gZYXYEk4UE3szC5D/pE9jj9/g/nTNK5icwIbNauxMZxQTNb88UPxsTawVt7/r68+druvyFptWkOGGntjLK7Ig4md+eqRnjpLeCZqK5t4I2nZ5pPmFvO9vJizUjtRwm9wpeFpO7Mcq3XGcbMcCagQkdVlkuDpjhu/OG7qrHtEwGVt+GiutahdKWycQaV/G3FxGhV8qtpmfCiSJveWmQgTNay1whEqx1t+mY8Mi4h2FooM3p5qyV0wR+OUysuovUSZ50+Fvf6fVcq2/aNo6JJHEsJ0m8JEnmTzjUZIVaGA5wIuLoaYmDDb1Agnm4eW2DHc2EB3MSz3VNmTdDlWX6hae2wVC4QTizHNMq7EkcTJXpbeR0tr74HhM6uaETCGuSQ2vRgckDzHpEehz2eJj0c4jlhL5lgzFM0E1Vl7RWk3QahiTeVOkaWCuMcYs0O84akWvVtlQzsC4JjeauCHa1+g2RDHnM+ASdNopQepXXG03UrlWdQPQGCc2mABMnwm43DCeuEq3WEFjcwm3JWW1hVtfZVr3DssXZ+p0+JnyxWETOzi5pFZtI7tREDgKERZ2mjrBUbBmo2HSC7wfFJkE16SEmPBEx0mrI0NimzBKjxfGCIQk1huA2C7Ug+k246UQY7Yrhhuw0yA0Si5LTbDyj2g4SGm2xgeQmq+k8cVYRK+EwoctTxGlA+HLhKpEQMTo8HCiCXYJ5TdeAilMqknnfjXJEbIhildUNAhURjCIwOQ3rENUEmOhSSwtLTkOoEc0I44eY8MJNG5gY4c6pAfZ0vSVRJnIN6iEBE63lrIWbbQmTKgoXgYlYMwyN05xjmAg1uSiKrbATLhN1QzaZSKTGI2wYTqg3D6b4oqYVeYzaRYLDCPO6bnQMoz0/E57UCV35ChstXZcN3UmZdIAEtBYsNc11YWAi3mi6KD3IhNM6NE4MydkhMqqLrY7ZrgUsE8yxDVLU9Fr4ps1h1DJkLDtbCM5A2xFGtx3JeSNgUexIBMsCqmlOjHipCLHDcjW68o3bglTTIQThSWIk7/LYqVEmYocICHXmbTu82JDNYuWa3EZFvdXkeNTh4ZgMTG7aktaQBeq72Cao+GDbYTVRQ21of21dQ0RvQwBwTUhIGtJ5ViNwRJM0wukIaWIRDHNE1wWuMbbfgQG6AFfBZdbNkNU0EWmQ/DSdcLIOXdoLIuiyk9cR0eAyEbNQvFm6MXeOha6Svl6AYjUneCpAYuVagkQ0GWmcE3KkoAlwGqYexKk9mGPNtzjWGxfOXNag7alNv5hveMwjdODAteGJIvMajhOsSdQoJnQqZxrhujdDGte47gE6ezVf8JhW6Z4mtlr0RQydAsIUau5+h+Nvi+3Vgoi0HNZ0n+2epqX0dVazjdmGRcS7VzELjdnulURgjtqzuuQx25gXuveWjBcd2w+XsYSxPX9/Fe/pvUOfVU9kDji/bCbDspkM6xkyCfMLavj3HqUFLY78vcfFNNs4lggLigz9fuzCJoVBJq8Xtvh/MzDRXywsfcDk4hZfaPct7izB5NP635vasmXLli1btmzZsmXL1jfW/wOkYK4A8d5odgAAAABJRU5ErkJggg==)

### Web API, REST, FETCH, Async, Request, Response
* Web API - Application Programming Interface, a framework or concept that provides REST functionalities across the web, supported by many programming languages.
* REST - Representational state transfer, the transferal of data across HTTP using a client/server model.
* FETCH - Getting data from somewhere.
* Async - Retrieving data without requiring a website refresh or reload.
* Request - Asking for data.
* Response - The data received after a request.

### CRUD
Create, Read, Update, and Delete. A database should use all of these to be considered... well, a database.