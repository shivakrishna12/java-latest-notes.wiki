# **String class**

* Generally, string is a sequence of characters. But in java, string is an object that represents a sequence of characters. String class is used to create string object.

 
**There are two ways to create String object:**

* By string literal(String name="shiva krishna")
* By new keyword(String name=new String("shivakrishna"))

**By string literal:**

Each time you create a string literal, the JVM checks the "string constant pool" first. If the string already exists in the pool, a reference to the pooled instance is returned. If the string doesn't exist in the pool, a new string instance is created and placed in the pool. For example:

![Alt text](/home/sk/ShivaKrishna/notes/string.JPG)




**By new Keyword::**

String name=new String("shiva krishna");---->stored in heap memory


# String Methods:

[String Methods](https://www.javatpoint.com/java-string-charat)

1.length();

2.CharAt();

3.indexOf();

4.toUpperCase();

5.toLowerCase();

6.toCharArray();

7.split(); returns array

8.trim();

9.subString();


# String Comparisions:

**1.== :**

  * compares hashcodes and returns boolean

**2.equals :**

  * compare content and returns boolean

**3.compareTo :**

  * compares ASCII codes  and return numbers






