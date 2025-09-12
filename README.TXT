#  Lab 3 Answers: 
 


## Part I – number-display project

## 1. Class vs Object diagram
- **Class diagram:** shows classes (`LabClass`, `Student`), their fields and methods, and associations (one-to-many between LabClass and Student).
- **Object diagram:** shows actual objects in memory at runtime (one `LabClass` object and three concrete `Student` objects linked to it).
- **Difference:** class diagram = blueprint; object diagram = snapshot of instances at a given time.

## 2. When can a class diagram change?
- When you **add, remove, or modify** fields/methods/relationships in source code (compile-time/design-time).

## 3. When can an object diagram change?
- At **runtime**, whenever objects are created or destroyed or their links change.

## 4. Field named `tutor`
```java
private Instructor tutor;

## 6. What should you do each time you call increment on minutes to decide whether it has rolled over and whether increment should therefore be called on the hours object?

Each time the display rolls over 60 add a one to the hours side to represent a full 60minutes cycle.

## 10. Error message for:
Error: non-static method getValue() cannot be referenced from a static context

## 11. Error message for:
display.setValue(int 5);

Error: '.class' expected

Fix: display.setValue(5);


## 16. Both a and b true or both false:
(a && b) || (!a && !b)

## 17. Only one true (exclusive or):
(a && !b) || (!a && b)



Part II – clock-display project

## 21. Can you work out why it starts at that particular time?:

It starts at this time because it has yet to be asigned a specific time, therefore nothing should be popping up without any given time.

## 23. How many times would you need to call the timeTick method on a newly created ClockDisplay object to make its time reach 01:00? How else could you make it display that time?

To reach to 1 on the left side of the clock we need to call the timeTick method 100x.

I could make it display that time by setting it with a command.

## 24. Define a NumberDisplay variable digit:
NumberDisplay digit = new NumberDisplay(10);

## 25. Rectangle variable:
Rectangle window = new Rectangle(20, 30); // example lengths

## 28. Two possible method calls:

p1.print("file.pdf", true);
p1.print("notes.txt", false);

int status = p1.getStatus(500);
int code = p1.getStatus(0);


## Part II: clock-display project

### 29.
Open the house project from chapter 1 and review the `Picture` class.  
What types of object are created by the constructor of `Picture`?

### 30.
List all the external method calls that are made in the `draw` method of `Picture` on the `Triangle` object called `roof`.

### 31.
Does the `Picture` class contain any internal method calls?

### 32.
What is the result of the expression `(8 % 3)`?  
In other words, what value remains when 8 is divided by 3?

### 33.
Try out the expression `(8 % 3)` in the Code Pad. Try other numbers.  
What happens when you use the modulo operator with negative numbers?

### 34.
What are all possible results of the expression `(n % 5)`, where `n` is an integer variable?

### 35.
What are all possible results of the expression `(n % m)`, where `n` and `m` are integer variables?

### 36. Challenge exercise
Change the clock from a 24-hour clock to a 12-hour clock.  
Be careful: This is not as easy as it might at first seem. In a 12-hour clock, the hours after midnight and after noon are not shown as `00:30`, but as `12:30`.  
Thus, the minute display shows values from 0 to 59, while the hour display shows values from 1 to 12!

### 37.
There are (at least) two ways in which you can make a 12-hour clock.  
One possibility is to just store hour values from 1 to 12.  
On the other hand, you can simply leave the clock to work internally as a 24-hour clock but change the display string of the clock display to show `4:23` or `4:23pm` when the internal value is `16:23`.  
Implement both versions. Which option is easier? Which is better? Why?



## Part III: midi-player project

## 38.
Open the midi-player project and create a `MidiPlayer` object on the object bench.  
Call the object’s `showInstruments` method.  
This will list some of the instruments that can be simulated by the MIDI system on your computer.  
The number at the left of the line of the listing identifies the number to use with the `MidiPlayer` for simulating a particular instrument.

## 39.
Call the `MidiPlayer` object’s `playNote` method with a note parameter `"C"` and a duration parameter of `12`.

## 40.
Call `playNote` with some different note letters (any of A, B, C, D, E, F or G) and different duration values.

## 41.
Create a `SimpleTune` object.  
Its `addNote` method takes the same parameters as the player’s `playNote` method: a note name and a duration.  
Call its `addNote` method several times and then call its `showNotes` method.  
What do you see? Could you play


## 51:

long millis = System.currentTimeMillis();
long seconds = millis / 1000;
// use a ‘cast’ to convert long integers to int.
int currentMinutes = (int) (seconds / 60 % 60);
int currentHours = (int) (seconds / (60 * 60) % 24);


52:

public String getDisplayValue() {
    return String.format("%02d", value);
}







