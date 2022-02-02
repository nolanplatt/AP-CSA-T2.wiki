# Arch FRQ Journal

## Overall Main Class
### Topic: Calling Other Classes (objects vs. static)
* One requirement was to make a single web-page or replit that contained all the FRQs. In order to accomplish this, I tried to move all the code from my individual replits into one replit and access all of them through a single selection menu.
### Bug: Calling Other Classes
* I realized I couldn't call the methods inside the individual FRQ classes using objects, then I realized the methods inside were static. Since static methods don't belong to the object, but to the class, I needed to use the Class itself to call the methods within.
### Topic: Scanner + Passing Objects
```
// Incorrect
Unit1 unitOneObj = new Unit1();
unitOneObj.process();

// Static
Unit1.process();
```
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

## Unit 3

## Unit 4

## Unit 5 Part 1 (5a)

## Unit 5 Part 2 (5b)

## Unit 6 Part 1 (6a)

## Unit 6 Part 2 (6b)

## Unit 7

## Unit 8

## Unit 9 Part 1 (9a)

## Unit 9 Part 2 (9b)

## Unit 10