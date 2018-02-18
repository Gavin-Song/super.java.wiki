# SuperString

Duplicates and extends the default functionality of a string. Many common methods are implemented, for ease of use. To create a SuperString, simply do

```java
SuperString s = new SuperString("Some string here");
```

All String methods are replicated in SuperString, along with a ton of new ones. All methods that have a String parameter are also overloaded to accept SuperString. All methods that normally return a String in the String class now return a SuperString (ie replace). If you want to use a string instead, simply add "String" to the method name. Example:

```java
SuperString s = new SuperString("Hello world!");
SuperString r = new SuperString("world");

// Note that it can accept both SuperString and String as a parameter
// Note that it returns SuperString, not String
SuperString replaced = s.replace(r, ""); 

// Adding a "String" to the method name returns a String
String replaced_str = s.replaceString(r, "");
```

Note: I will not repeat overridden methods, or the String variant of methods in the documentation. 

# Non-static methods


## after(String a)

Returns the substring after the first occurrence of a. If a is not present, returns the entire string. Example:
```java
new SuperString("This class is cool").after("is "); // Returns "cool"
new SuperString("This class is cool").after("doesn't exist"); // Returns "This class is cool"
```

## before(String a)

Returns the substring before the first occurrence of a. If a is not present, returns the entire string. Example:
```java
new SuperString("This class is cool").before(" is"); // Returns "This class"
new SuperString("This class is cool").before("doesn't exist"); // Returns "This class is cool"
```

## between(String a, String b)

Returns the substring between 2 strings. If either a or b is not present, will default to 0 and string.length, respectively, as indices for the substring. Example:
```java
new SuperString("<p>Some text</p>").between("<a>", "</p>"); // Returns "Some text"
new SuperString("<p>Some text and more").between("<p>", "</p>"); // Returns "Some text and more"
new SuperString("Some text</p>").between("<p>", "</p>"); // Returns "Some text"
```