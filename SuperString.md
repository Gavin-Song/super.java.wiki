# SuperString

Duplicates and extends the default functionality of a string. Many common methods are implemented, for ease of use. To create a SuperString, simply do

```java
SuperString s = new SuperString("Some string here");
```

**All String methods are replicated in SuperString**, along with a ton of new ones. All methods that have a String parameter are also overloaded to accept SuperString. All methods that normally return a String in the String class now return a SuperString (ie replace). If you want to use a string instead, simply add "String" to the method name. Example:

```java
SuperString s = new SuperString("Hello world!");
SuperString r = new SuperString("world");

// Note that it can accept both SuperString and String as a parameter
// Note that it returns SuperString, not String
SuperString replaced = s.replace(r, ""); 

// Adding a "String" to the method name returns a String
String replaced_str = s.replaceString(r, "");

// This also applies to methods that return String[]
```

Note 1: I will not repeat overridden methods, or the String variant of methods in the documentation. 
Note 2: SuperString is immutable. All methods return a new SuperString as a result.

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

## camelize()

Converts a string from underscore-case or dash-case to CamelCase (Class style). Example:
```java
new SuperString("some_short-text").camelize(); // Returns "SomeShortText
```

## capitalize()

Capitalizes the first letter, then lowercases the rest of the string (Ignores words). Example:
```java
new SuperString("hEllO WoRlD")capitalize(); // Returns "Hello world"
```

## chompLeft(String prefix)

If prefix is at the beginning of the string, remove it. Example:
```java
new SuperString("/command").chompLeft("/"); // Returns "command"
new SuperString("command").chompLeft("/"); // Returns "command"
```

## chompRight(String suffix)

If suffix is at the end of the string, remove it. Example:
```java
new SuperString("cool!").chompRight("!"); // Returns "cool"
new SuperString("cool").chompRight("!"); // Returns "cool"
```

## chunk(int chunks)

Chunks the string into chunks of size `chunks`. It is possible the last chunk could be shorter than the rest, if the string doesn't divide chunks evenly. Example:
```java
new SuperString("hello world").chunk(2); // Returns {"he", "ll", "o ", "wo", "rl", "d"}}
```

## chunkIntoNChunks(int n)

Chunks the string into `chunks` chunks. It is possible the last chunk could be shorter than the rest, if the string doesn't divide chunks evenly. Example:
```java
new SuperString("hello world").chunkIntoNString(3); // Returns {"hell", "o wo", "rld"}
```

## collapseWhitespace()

Removes duplicate whitespace in the string, replacing with a single space. Example:
```java
new SuperString("test    test \n test").collapseWhitespaceString(); // Returns "test test test"
```

## count(String substring, boolean allow_overlap)

Counts how many times substring appears in the string. If allow_overlap is true, then it will count overlapping matches. Example:
```java
new SuperString("ababababa").count("aba"); // Returns 2, since it avoids overlaps
new SuperString("ababababa").count("aba", true); // Returns 4
```

## dasherize()

Converts from camelCase to dashes. Example:
```java
new SuperString("CamelCase Test").dasherize(); // Returns "camel-case test"
```


## delete(int start_index, int end_index=start_index+1)

Returns the string with the portion from start_index to end_index deleted. If end_index is not provided, deletes just the character at start_index. Example:
```java
new SuperString("hi").delete(0); // Returns "i"
new SuperString("hello").delete(0, 2); // Returns "llo"
```

## ensureLeft(prefix)

Makes sure the left of the string starts with prefix. If it doesn't it prepends prefix to the string, otherwise returns the string unchanged. Example:
```java
new SuperString("test").ensureLeft("/"); // Returns "/test"
new SuperString("/test").ensureLeft("/"); // Returns "/test"
```



