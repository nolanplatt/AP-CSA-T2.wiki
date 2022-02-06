<h3> <a href="https://replit.com/@ChristopherRub3/Chris-CollegeBoard-FRQs?embed=true"> Replit Code </a> </h1>


<h1>FRQ2 Using Objects</h1>
<h2>Create a Method (Class Function)</h2>

```Java
    public void display() {
        System.out.println(this.seq);
    }
```

<h2>Initialize Class (Create an object from a class)</h2>

```Java
LightSeq GradShow = new LightSeq("0101 0101 0101");
```

<h2>Call object method</h2>

```Java
String resultSeq = GradShow.insertSegment("1111 1111", 4);
```

<h1>FRQ3 Boolean Expressions and if Statements</h1>

<h2> if - else if - else Statements </h2>
<p> if previous "if" statement is not fulfilled, move onto else if </p>
<p> if "else if" and "if" statements not fulfilled, move to else statement and continue </p>

```Java
      if (new2 == 1) {
        ...
      } else if (new2 == 2) {
        ...
      } else if (new2 == 3) {
        ...
      } else {
        ...
      }
    } else if (bool == false) {
      ...
    }
```


<h1>FRQ4 Iteration</h1>
<h2>While loop (Repeats until a condition is met)
Condition contains a compound boolean statement</h2>

```Java
while (round <= maxRounds && p1coins >= 3 && p2coins >= 3) {
 ...
}
```

<h1>FRQ5 Writing Classes</h1>
<h2>Getter allows private variables to be called
Without getter variable would not be accessible outside of the class</h2>

```Java
  public void setAddress(String a) {
    address = a;
  }
```

<h2>Setter mutates class variable</h2>

```Java
  public void Invitation(String a) {
    address = a;
    hostName = "Host";
  }
```

<h2>void methods do not accept a return
classes with other method types require a return, and return a value</h2>

```Java
public void invite(String guest)
{
 System.out.println("Dear "+ this.hostName +", please attend my event at "+ this.address +". See you then, "+ guest + ".");
}
```

<h1>FRQ6 Array</h1>
<h2>Arrays have set lengths
Arraylists do not have set lengths (more similar to a python list)</h2>

```Java
ArrayList<String> list = new ArrayList<String>();

list.add(userWord);
list.add(userWord2);
```

<h2> Enchanced for loops iterates through entire array without need for multiple statements </h2>

```Java
    for (String word : words) {

      // checks to see if suffix of word contains "ing"
        if (word.endsWith("ing")){
          // if word contains "ing" then prints that word
          System.out.println(String.valueOf(index++)+": " + word);
        }
    }
```

<h1>FRQ7 ArrayList</h1>
<h2>Arraylists are objects
List is not</h2>

```Java
import java.util.ArrayList;
```

<h2>Since ArrayLists are objects, they have methods
Lists do not use methods
Ex: Adding to an ArrayList requires a method</h2>

```Java
private ArrayList<String> possibleNames;
possibleNames.add("test");
```

<h1>FRQ8 2D Array</h1>

<h2> Declare compound boolean variable </h2>
```Java
   private Plot[][] farmPlots;
```

<h2> Initialize 2D Array </h2>

```Java
    Plot[][] plots = { { p1, p2, p3 }, { p4, p5, p6 }, { p7, p8, p9 }, { p10, p11, p12 } };
```

<h1>FRQ9 Inheritance</h1>
<h2>Subclass (child) extends parent class</h2>

```Java
public class Herbivore extends Animal {
 ...
}
```

<h2>Super allows subclass to refer to parent class (variables, methods, etc)</h2>

```Java
super(title, author);
```

<h2>Subclass inherits attributes from main class</h2>

```Java
public class BookListing extends Book {
    private String illustrator;

    public BookListing(String title, String author, String illustrator) {
        super(title, author);
        this.illustrator = illustrator;
    }
```

<h1>FRQ10 Recursion</h1>
<h2>Recursive function calls itself until condition is met</h2>

```Java
  public static int GCF(int a, int b) {
    if (b == 0) {
      return a;
    } else {
      return (GCF(b, a % b));
    }
  }
```
