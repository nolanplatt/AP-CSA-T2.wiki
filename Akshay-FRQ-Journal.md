## Unit 2
* using methods of newly created objects, `gradShow.display()`
* replaceFirst built-in method
* square root method from `Math`

## Unit 3
* if statements
* boolean expressions and operators used, for example: `!used`
* probably could be more efficient, should use `Object.equals` instead of `==` in future. 

## Unit 4
* String concatenation
* `.charAt()` method
* methods of strings such as `.length()`
* More operators: `((round % 3) > 0)` and chaining them: `!(playerOneCoins < 3) || !(playerTwoCoins < 3) || !(maxRounds < rounds)`

## Unit 5
* multiple objects, storing different data in each one: `PasswordGenerator pw1 = new PasswordGenerator(4, "chs");` and `PasswordGenerator pw2 = new PasswordGenerator(6, "A");`
* using ArrayLists to manage passwords in password generator: `ArrayList<String> passwords = new ArrayList<String>();`
* formatting integer as string: `String strValue = String.format("%d", value);`
* appending to a string of numbers: `numberString = numberString + strValue;`

## Unit 6 
* More use of `ArrayLists` and `.substring()`: 
EX: `ArrayList<String> words = new ArrayList<>(Arrays.asList("ten", "fading", "post", "card", "thunder", "hinge", "trailing", "batting"));`
EX: `if (word.substring(word.length() - 3).equals(str)) {`
* Looping through arrays: 
```java
    public void computeWages(double fixedWage, double perItemWage) {
        for(int a = 0; a < itemsSold.length; a++) {
            if(itemsSold[a] > bonusThreshold) {
                wages[a] = (fixedWage + perItemWage * itemsSold[a]) * 1.1;
            } else {
                wages[a] = fixedWage + perItemWage * itemsSold[a];
            }
        }

    }

```

## Unit 7 
* Use of ArrayLists again
* Multiple loops iterating through characters of strings and arrays
* More work done in constructor besides just passing variables:
```java
    public UserName(String firstName, String lastName) {
        String uname = lastName;
        for(int i = 0; i < firstName.length(); i++) {
            uname = uname + firstName.charAt(i);
            System.out.println(uname);
            possibleNames.add(uname);
        }
        System.out.println(possibleNames);
    }

```