# Java code with examples

### How to use data from the resources directory?
```java
public class Example{
    String pathToResources = Example.class.getClassLoader().getResource("documents/tests.txt").toURI();     
}
```
---
# Java knowledge from Udemy

1. Project name should start with **upper case**
2. This two lines are equal 
```java
String car = "KIA";
boolean isForbidden = car == "KIA" ? true : false;
boolean isForbidden = (car == "KIA");
```
3. We use _d_ letter in **double declaration** -> double value = 30.00**d**; 

## Java shortcuts 
- **psvm** - create main() method declaration
- **sout** - add to code _System.out.println();_
 
## Dictionary
- **Access modifier** - public, protect, private
- **Code block** - {...}
- A **method** is a collection of statement, one or more, that perform an operation.
- **Assignment operator** - = 
- **Equality operator** - == 
- **Logical operators** - AND(&&), OR(||), NOT(!) 
- **Ternary operator** == **Condition ?: operator** - condition ? trueStatement : falseStatement
```java
int ageOfClient = 20;
String ageText = ageOfClient >= 18 ? "Over eighteen" : "Still a kid";
```
- **Remainder operator** - %
---
# How to build good maven pom file 

- The **javafaker** dependency must be declared after serenity-core
