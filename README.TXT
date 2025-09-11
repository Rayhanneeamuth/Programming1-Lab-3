#  Lab 3 Answers: 
 


## Part I – number-display project

### 1. Class vs Object diagram
- **Class diagram:** shows classes (`LabClass`, `Student`), their fields and methods, and associations (one-to-many between LabClass and Student).
- **Object diagram:** shows actual objects in memory at runtime (one `LabClass` object and three concrete `Student` objects linked to it).
- **Difference:** class diagram = blueprint; object diagram = snapshot of instances at a given time.

### 2. When can a class diagram change?
- When you **add, remove, or modify** fields/methods/relationships in source code (compile-time/design-time).

### 3. When can an object diagram change?
- At **runtime**, whenever objects are created or destroyed or their links change.

### 4. Field named `tutor`
```java
private Instructor tutor;

### 10. Error message for:
NumberDisplay.getValue()

### 11. Error message for:
display.setValue(int 5);

display.setValue(5);


### 16. Both a and b true or both false:
(a && b) || (!a && !b)

### 17. Only one true (exclusive or):
(a && !b) || (!a && b)



Part II – clock-display project

### 24. Define a NumberDisplay variable digit:
NumberDisplay digit = new NumberDisplay(10);

### 25. Rectangle variable:
Rectangle window = new Rectangle(20, 30); // example lengths

### 28. Two possible method calls:

p1.print("file.pdf", true);
p1.print("notes.txt", false);

int status = p1.getStatus(500);
int code = p1.getStatus(0);





