## Lab - 2
### 1. UMKC shop

**Objective**: To create UMKC shop with a dictionary of books and prices respectively. When user query by range, list of all books available in that range has to be displayed.

**Input**: 

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/1input.PNG)

**Implementation**:  Dictionary of books and prices are added to UMKC shop. User is prompt to enter low and high prices in a range. Code iterates over the existing dictionary and add books, if price in range, to list. finally returns the list.

**Output**:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/1out.PNG)

### 2. Contact List

**Objective**: To create Contact List and perform following operations on it.
Two classes Contact and ContactList are created.
Respective functions to perform each operation are created in ContactList class

**Input**:  User is asked to select from list of suppoerted operations

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/2.in1.PNG)

**a. Add Contact**:  
**_Implementation_**:  Create an object of Contact class by passing name, number and email as arguments to the constructor. Object created is then added to Contact List.

**Output**

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/2.%20add%20contact.PNG)

**b. Edit Contact by Name**: 

**_Implementation_**:  Search for contact by name in contact list. if found return object else print error message.
If contact is found in list. User can select from options to update name/number/email. Finally, contact object in contactlist is updated with new values.

**Output**

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/2.edit.PNG)

**c. Display Contact by Name**:  

**_Implementation_**:  Iterate over contact list and search for contact by name comparison. if found, contact is displayed

**Output**

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/2.dis%20name.PNG)

**d. Display contact by Number**: 

**_Implementation_**: Iterate over contact list and search for contact by number comparison. if found, contact is displayed

**Output**

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/2.disp%20num.PNG)

### 3. Student Enrollment System

**Objective**: To design and implement student enrollment system. 

**Implementation**: 
Following Classes are created and their details are as follows
* _System_: This class performs all operations like,

        Add Student/Staff member/course to system
        Enroll student into course
        Returns details of each entity as requested

* _Staff_: Super class for TeachingStaff, NonTeachingStaff and StudentAssistant
* _TeachingStaff_: Subclass of staff for teaching. Add course, assign grade
* _NonTeachingStaff_: Subclass of staff
* _Student_: General class of student. Enroll in course, 
* _Cashier_: Check student bills and share feed with System class during enrollment
* _FullTimeStudent_: Subclass of Student
* _PartTimeStudent_: Subclass of Student. PartTime and FullTIme students differ in allowed no. of credits for enrollment
* _StudentAssistant_: Multiple Inheritance, subclass of Staff and Student
* _Course_: Add student, Grade, etc.,

**Input**

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/3input.PNG)

**Output**

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/3out.PNG)

### Most frequent item in list(Numpy)

**Objective**: To find most frequent item in a randomly generated vector

**Implementation**: numpy library is used to generate vector randomly. Iterate vector and implement value in vec_mod if vec value and vec_mod index are equal. Index with maximum value is the item most repeated in vector

**Input & Output**

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab2/Documents/4.PNG)