# Arch FRQ Journal

## How to run FRQs

### Link to Replit
[Arch's FRQ Menu](https://replit.com/@ArchHuang/Archs-FRQ-Menu)

### How to run
1. Click the green "Run" button at the top.
1. Type in a number when prompted, matching the examples listed.
1. Input what the FRQ asks
1. Success! The program will loop back to step 2. Type "quit" in order to exit the program.

## Overall Main Class

### Topic: Calling Other Classes (objects vs. static)
* One requirement was to make a single web-page or replit that contained all the FRQs. In order to accomplish this, I tried to move all the code from my individual replits into one replit and access all of them through a single selection menu.

### Bug: Calling Other Classes
* I realized I couldn't call the methods inside the individual FRQ classes using objects, then I realized the methods inside were static. Since static methods don't belong to the object, but to the class, I needed to use the Class itself to call the methods within.
```
// For a non-static method:
Unit1 unitOneObj = new Unit1();
unitOneObj.process();

// For a static method:
Unit1.process();
```

### Topic: Scanner + Passing Objects
* Setting up a scanner:
```
import java.util.Scanner;
Scanner scanObj = new Scanner(System.in);
System.out.println("Input:");
String input = scanObj.nextLine();
```
* Using multiple scanners for each class ran into errors, and they'd each need to have their own separate names. In order to fix this, I could pass the existing scanner Object into each of the classes that need user input, and use scanObj from there.
```
class Main {
  public static void main(String[] args) {
    Unit1.process(scanObj);
  }
}

class Unit1 {
  public static void process(Scanner scanObj) {
    int unitOneInput = scanObj.nextLine();
  }
}
```

### Bug: Scanner Input Type
* A bug I found was that some inputs would randomly be skipped over. I spent a while trying to find what caused it, but I managed to find it in the end. I was using a single Scanner Object and passing it to other the other classes, but I would sometimes switch data types depending on what College Board wanted.
* Most of the time, they wanted a String, so I mostly used scanObj.nextLine(). However, the issue came when I tried to use other data types like scanObj.nextInt(), scanObj.nextDouble(), or scanObj.nextBool(). The input would be fine, but the moment I switched back to scanObj.nextLine(), the input would be skipped.
* In order to fix this issue, I needed to find a way to always use scanObj.nextLine(). For integers and doubles, I ended up using the Integer and Double wrapper class in order to parse the result from the String into an int or double.
```
Integer.parseInt(scanObj.nextLine());
Double.parseDouble(scanObj.nextLine());
```
* For a boolean I had to basically make a setter and getter for a local variable, as well as error checking and preventing empty inputs.
```
boolean rsvp = false;
String rsvpString = "";
boolean inputEmptyOrWrong = true;

while (inputEmptyOrWrong == true) {
  System.out.println("Input rsvp (true or false):");
  rsvpString = scanObj.nextLine();
  if (rsvpString.equals("true") || rsvpString.equals("false")) {
    inputEmptyOrWrong = false;
  }
}

if (rsvpString.equals("true")) {
  rsvp = true;
}
else if (rsvpString.equals("false")) {
  rsvp = false;
}
```

## Unit 2

### Topic: Using Objects
* Unit 2 was fairly straightforward, using the gradShow Object in order to call the methods contained within LightSequence. Since CollegeBoard omitted the implementation from the LightSequence class, I had to code it myself.

### Topic: String Ops and Math
* I had to use a few existing Java libraries and operations in order to complete this FRQ.
* In relation to String Ops, 2d required a custom method that inserted a segment in the middle of a string. In order to solve this, I used the .substring() method in order to split the string in half, then concat the segment in between the string. The .substring() method takes in two parameters, one is the starting index and the other is the ending index. As an example, "ABCDEFG".substring(2, 5); would return "CDE".
```
public String insertSegment(String segment, int ind) {
  String sequenceStart = sequence.substring(0, ind);
  String sequenceEnd = sequence.substring(ind);
  String resultSeq = sequenceStart + segment + sequenceEnd;
  return resultSeq;
}
```
* 2e required the ability to cut out a part from a string. In order to accomplish this, I used the .replaceFirst() method. The .replaceFirst() method takes two parameters, the first one being the segment within the string you wish to replace, the second one being what you want to replace it with. As an example, "TREES".replaceFirst("EE", ""); would return "TRS".
* 2f required the pythagorean theorem. c = √(a^2 + b^2).
```
double c = Math.sqrt(Math.pow(a, 2) + Math.pow(b, 2));
```

## Unit 3

### Topic: Boolean Expressions and if Statements
* This was one of the simplest units, as it did not require an external class to call from. Booleans and if statements are pretty basic at this point.

### Bug: String Comparisons
* While working on the class, I encountered a bug. 2d required two strings to be compared against each other, and to print "true" if they match and "false" if they don't. I first tried:
```
if (option1 == option2) {
  System.out.println("true");
}
```
* The code doesn't work because the "==" comparison operator only works on primitive types, like ints, doubles, or booleans. In order to compare strings, one must use the .equals() method.
```
if (option1.equals(option2)) {
  System.out.println("true");
}
else {
  System.out.println("false");
}
```

## Unit 4

### Topic: Iteration
* Unit 4 was tricky. It looked simple, with only one part, but the part required you to detect the longest streak of letters in a string, then print out the letter detected and the amount that was consecutively found.
* In order to solve this, I used a character array, a nested for loop, and a double pointer algorithm in order to detect the longest streak and keep a memory of the previous longest streak. I'm too lazy to rethink and retype my thought process from the time, so I'll just leave the code and comments here instead.
```
public static void longestStreak(String str) {
  // Initialize Variables
  char longestChar = '?';
  int lengthChar = 0;
  int i = 0;
  int j = 0;

  // Unit 4a
  char[] charArray = str.toCharArray();
  while (j < charArray.length) {
    // Move J forward on start.
    if (j == 0) {
      j++;
    }
    // If J finds a duplicate, move J forward.
    else if (charArray[j] == charArray[i]) {
      j++;
      // When J reaches the last value of the array, check one last time.
      if (j == charArray.length) {
        if (j - i > lengthChar) {
          longestChar = charArray[i];
          lengthChar = j - i;
        }
      }
    }
    // If J reaches a new letter, check if the letter and amount is greater than the previously recorded value. If so, overwrite the value.
    else if (charArray[j] != charArray[i]) {
      if (j - i > lengthChar) {
        longestChar = charArray[i];
        lengthChar = j - i;
      }

      i = j;
      j++;
    }
  }

  // Print end result.
  System.out.println(longestChar + " " + lengthChar);
  // Arch Unit 4a Complete :D
}
```

## Unit 5 Part 1 (5a)

### Topic: Writing Classes
* At this point writing classes is simple enough, it was already done in previous units so I didn't run into any issues or new experiences. It was good practice though.

## Unit 5 Part 2 (5b)

### Bug: ArrayList wasn't static
* This time, we needed to use an ArrayList and add elements to it using different objects. However, when we were asked to print out the number of items in the ArrayList, both objects printed out a value that was different than the other object.
* I eventually figured out that the reason for this is because each object has its own instance of the ArrayList, and only added elements to its own ArrayList and counted those. The static keyword on the ArrayList could allow it to become an instance of the class instead of the objects, making only one ArrayList exist at once. That way, both objects would be adding and counting items from the same ArrayList.
```
static ArrayList<String> passwords = new ArrayList<String>();
```

### Feature: Input Loop
* By using a while loop and stopping condition, I could allow the user to create as many passwords as they wanted and stop whenever.
```
boolean running = true;

while (running == true) {
  System.out.println("What do you want to do?\nOptions: pwCount, pwGen, quit");
  String SELECTION = scanObj.nextLine();

  if (SELECTION.equals("pwCount")) {
    System.out.println(pw3.pwCount());
  }
  else if (SELECTION.equals("pwGen")) {
    System.out.println(pw3.pwGen());
  }
  else if (SELECTION.equals("quit")) {
    running = false;
  }
}
```

## Unit 6 Part 1 (6a)

### Topic: Array
```
String[] wordArray = {"ten", "fading", "post", "card", "thunder", "hinge", "trailing", "batting"};
```

### Topic: Enhanced For Loop
```
// Enhanced For Loop
for (String word : wordArray) {
  // If the word ends in "ing", print it.
  if (word.endsWith("ing")) {
    System.out.println(word);
  }
}
```

### Topic: String Ops (.endsWith)
* .endsWith() is a conditional statement for Strings similar to .compare() or .equals(), but it just detects the suffix of the String. Or whatever gets put in as an argument.

## Unit 6 Part 2 (6b)

### Topic: Math
* Math.min will return the lowest value out of all values passed into it. Math.max does the same, but with the largest value. Together, it allowed me to fill the requirement of removing the lowest and highest wages from the mean wage calculation.
```
public double computeBonusThreshold() {
  for (int i = 0; i < itemsSold.length; i++) {
    bonusThreshold += itemsSold[i];
    minimum = Math.min(minimum, itemsSold[i]);
    maximum = Math.max(maximum, itemsSold[i]);
  }
  bonusThreshold -= (minimum + maximum);
  bonusThreshold = bonusThreshold / (itemsSold.length - 2);
  return bonusThreshold;
}
```

## Unit 7

### Bug: For loop combined with ArrayList removal
* The code below was my first attempt at meeting the CollegeBoard requirement of only printing names in the ArrayList that don't exist in the existing usedNames array. However, I noticed that each time it removed a value from the ArrayList, it would skip over checking the next value.
```
for (int i = 0; i < possibleNames.size(); i++) {
  if (isUsed(possibleNames.get(i), usedNames)) {
    possibleNames.remove(i);
  }
  else {
    System.out.println(possibleNames.get(i));
  }
}
```
* The cause of this is because the variable i acts as a pointer of sorts, and starts at index 0. It checks the value, and if it works, it gets printed out. Afterwards, i++ moves the pointer up to index 1. However, if it doesn't work, it deletes the value from the ArrayList. This causes each variable past it to shift down one, causing 1 -> 0, 2 -> 1, 3 -> 2, and so on. So when i++ moves the pointer to index 1, it's checking the element that used to be in index 2. The element in index 1 never got checked, since it moved to index 0 as the pointer moved to index 1.
* One fix I thought of and actually implemented was flipping the for loop, making i start from the length of the array - 1. This way, when it deletes a value, the rest of the values don't shift over. However, I chose not to use this method because it prints the names backwards as well. It doesn't matter, but I just didn't like it.
* Instead, I fixed it by just moving i back 1 each time it deletes an element. This way, it accounts for each element shifting over.
```
for (int i = 0; i < possibleNames.size(); i++) {
  if (isUsed(possibleNames.get(i), usedNames)) {
    possibleNames.remove(i);
    i--; // This is used to prevent the arrayList from skipping over the next value after it removes something.
  }
  else {
    System.out.println(possibleNames.get(i));
  }
}
```
* In hindsight I could've just not removed elements from the ArrayList and avoided this whole ordeal. But what's the fun in that?

## Unit 8

### Topic: 2D Array
```
Plot[][] farmPlots = {
      {new Plot("corn", 20), new Plot("corn", 30), new Plot("peas", 10)}, 
      {new Plot("peas", 30), new Plot("corn", 40), new Plot("corn", 62)}, 
      {new Plot("wheat", 10), new Plot("corn", 50), new Plot("rice", 30)}, 
      {new Plot("corn", 55), new Plot("corn", 30), new Plot("peas", 30)}};
```

### Topic: Plot Data Type!?
* The new Plot class created has no functions on its own, rather, it seems to just contain two data types. The Plot class consists of a String combined with an int, and it only has a constructor, and a function to return either the String or the int. This makes it more similar to some kind of tuple data type than a class.

### Bug: toString() prints out the Array address
* I realized that when trying to print out an element or index of the 2D Array with type Plot, that it returns an array address. This makes sense, as I'm trying to print out both a String and int at the same time, which won't work. However, not even the .toString() method fixed the issue! (Did you know that trying to print an array implicitly uses the .toString() method already?)
* Normally if an array has a data type of String, printing it out normally will return the array address. Using the .toString() method will allow it to return the String instead of the address.
* I then realized that I could overwrite the .toString() class within the Plot class, making it combine the String and int variables and return a string that contains both values. I could even specify the format of the string, allowing it to look like whatever I wanted!
```
public class Plot {
  private String cropType;
  private int cropYield;

  // Prevents the address of the array from being printed out.
  public String toString() {
    return (cropType + ", " + cropYield);
  }
}
```
```
public class ExperimentalFarm {
  private Plot[][] farmPlots;

  // This way I can return position of the array instead of the value.
  private int highestYieldRow = -1;
  private int highestYieldColumn = -1;
  public int getHighestYieldRow() {
    return highestYieldRow;
  }
  public int getHighestYieldColumn() {
    return highestYieldColumn;
  }

  public ExperimentalFarm(Plot[][] p) {
    farmPlots = p;
  }

  // Returns the plot with the highest yield for a given crop type, as described in part (a).
  public Plot getHighestYield(String c) {
    // Setting it to -1 at the start in order to see if it doesn't change.
    highestYieldRow = -1;
    highestYieldColumn = -1;

    int highestYield = 0;

    for (int i = 0; i < farmPlots.length; ++i) {
      for(int j = 0; j < farmPlots[i].length; ++j) {
        if (c.equals(farmPlots[i][j].getCropType())) {
          if (farmPlots[i][j].getCropYield() >= highestYield) {
            highestYieldRow = i;
            highestYieldColumn = j;
            highestYield = farmPlots[i][j].getCropYield();
          }
        }
      }
    }
    
    // If the program did not find any of the selected crop (highestYieldRow didn't change from it's starting value), return null. Otherwise, return the Plot array and indexes.
    if (highestYieldRow == -1 || highestYieldColumn == -1) {
      return null;
    }
    else {
      return farmPlots[highestYieldRow][highestYieldColumn];
    }
  }
}
```
```
class Unit8 {
  public static void printPlotLocation(ExperimentalFarm farm) {
    if (farm.getHighestYieldRow() != -1) {
          System.out.println("Plot[" + farm.getHighestYieldRow() + "][" + farm.getHighestYieldColumn() + "]");
    }
  }
}
```

## Unit 9 Part 1 (9a)

### Topic: Inheritance
* Inheritance. The Book class was created with a title and author, while a PictureBook class was created that had a title, author, AND illustrator. I also changed the private variables in Book to protected, that way child classes like PictureBook can access them. Not too bad, unless...
```
public class Book {
  // private String title;
  // private String author;
  protected String title;
  protected String author;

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

  public void printBookInfo() {
    System.out.println(title + ", written by " + author + " and illustrated by " + illustrator);
  }
}
```

### Bug: [Java] Implicit super constructor Book() is undefined. Must explicitly invoke another constructor
```
PictureBook.java:4: error: constructor Book in class Book cannot be applied to given types;
  public PictureBook(String t, String a, String illustrator) {
                                                             ^
  required: String,String
  found: no arguments
  reason: actual and formal argument lists differ in length
1 error
exit status 1
```
* ...excuse me? What is this? Well, apparently is was due to the Book class not having a default constructor to work with, complaining that I couldn't just create a new constructor in PictureBook with 3 arguments overwriting the Book's constructor with 2 arguments.
* I fixed this issue after a long time of trial and error. Turns out, I just needed a default constructor within the Book class. That fixed the issue, although I'm not 100% sure what went on behind the scenes. Oh well, as they say, "If it works, it works".
```
public class Book {
  // private String title;
  // private String author;
  protected String title;
  protected String author;

  public Book(String t, String a) {
    title = t;
    author = a;
  }

  // Explicitly defines the Book() default constructor in order to not have an error.
  public Book() {
    title = "";
    author = "";
  }

  public void printBookInfo() {
    System.out.println(title + ", written by " + author);
  }
}
```

### Bug: toString() prints out the ArrayList address
* Same issue as Unit 8. I just fixed it again by adding the .toString() overriding method to both the Book and PictureBook classes.

## Unit 9 Part 2 (9b)

### Topic: Inheritance
* The protected variable only allows child classes to use it. In comparison, private allows no other class while public allows all classes.
* The extends keyword brings all the methods and attributes (except private ones) from the parent class. Inheritance!
```
public class Animal {
  protected String diet;
  protected String species;
  protected String name;
}

public class Herbivore extends Animal {
  public Herbivore(String species, String name) {
    diet = "herbivore";
    this.species = species;
    this.name = name;
  }
}
```
* I didn't really use late binding, although I could've. It's when you create an object from a parent class, but use a constructor from a child class.
```
// What I used:
Herbivore gary = new Herbivore("giraffe", "Gary");

// Late Binding (I didn't use this one)
Animal gary = new Herbivore("giraffe", "Gary");
```

### Bug: [Java] Implicit super constructor Book() is undefined. Must explicitly invoke another constructor
* Same issue as Unit 9 Part 1 (9a). Same solution.

## Unit 10

### Topic: Recursion
* Calling the function inside of the function, running it over and over until returning something (breaking out of the function). The rest of the code in the function will stop if the function gets called inside the function, only continuing to run after the recursion is over.
* For example if I have a function that [increases a by 1] [calls itself (until a is greater than 5)] [increases b by 2], the program will FIRST increase a by one 5 times, ONLY THEN start adding 2 to b for as many times as the function was ran.
* This is a really neat greatest common factor algorithm that college board provided the logic for. I coded it based on the logic, and found it really cool that the swapping of a and b while modulating the second parameter causes an implicit sorting of the two numbers, then recursively finds the greatest common factor by getting the remainder of the larger value.
```
public static int gcf(int a, int b) {
  int c = -1;
  if (a % b == 0) {
    c = b;
  }
  else {
    c = gcf(b, a % b);
  }
  return c;
}
```