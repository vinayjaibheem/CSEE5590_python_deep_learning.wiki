### Member 1 Name: Fatema Hasta
### Class id: 10

### Member 2 Name: Vinay Jaibheem
### Class id: 11

### ICP team ID: 9        

### Video Link: https://www.youtube.com/watch?v=MwhEo_9c7Fk&t=6s          

### Github Source Code Link: https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/tree/master/LAB%201          

**Introduction:**

In this lab assignment we will learn operations on strings, reading and writing a text file, python programming, creating classes and declaring members inside the class, set operation on class, declaring default constructor, OOPS concept, use of “self” keyword, and finally working with Beautiful soup framework. Where Beautiful soup framework is mainly used in web scraping.

**Objective:**

Objectives are as follows, 
1) Find the first non-repeated characters in given string. 
2) Write a program to remove everything present in file A which is inside file B. 
3) Defining two classes representing two subjects and members inside those classes, and finally finding total number students enrolled in a particular course using symmetric difference of sets. 
4) Write a program to which represents hospital management system and trying all operations on it like inheritance, access modifiers, constructor declaration. 
5) Program to extract contents of web page using request library and parsing the contents using Beautiful soup framework.

**Approaches:**

1)	Utilized string append, replace, looping statement such as for loops, list data structure.
2)	Used “with open” to read files, append method to join the separate words to form sentence.
3)	Set difference on student list
4)	Defining all members in class and oops concept
5)	Establishing http connection by using “request” framework and extracting contents of web page using Beautiful soup framework.

**1. Searched in a string and found the first non-repeated characters in that string
Input:Deep data structure
Output: p**

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest10.png)

In the above screenshot, we can see that our input string is deep data structure which is separated to individual characters and stored in a list.

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest11.png)

**2. Programmed a code such that it removes everything in the File1 which is inside File2**

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest20.png)

We wrote a program which reads all the information from file A and file B and stores the information in two different lists. And finally, in third list we will put the words which are not matched in both the files.

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest21.png)

**3. Finding the list of students who are attending “python” classes but not “Web Application”**

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest30.png)
Wrote a program where we will make use “difference” method which is available in python to find the difference of two sets.

**4. Python program to create the following management systems. 
a. Hospital admission System (e.g. classes Patient, Doctor, Medical Admission Clerk, Book, Nurse,etc.)
Prerequisites: 
a. Your code should have at least five classes
b. Your code should have _init_ constructor in all the classes
c. Your code should show inheritance at least once
d. Your code should have one super call
e. Use of self is required
f. Use at least one private data member in your codeg. Use multiple Inheritance at least once
h. Create instances of all classes and show the relationship between them**

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest40.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest41.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest42.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest43.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest44.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest45.png)

**5. Programmed a code which downloads a webpage containing a table using Request library, then parses the page using Beautifusoup library**

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest50.png)

![](https://github.com/vinayjaibheem/CSEE5590_python_deep_learning/blob/master/LAB%201/Documentation/quest51.png)

In the above screenshot, used beautiful soap library to parse the table, hence the table rows and hence the table cells and table headers and then stored all this into a text file.