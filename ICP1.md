###1. Differences between python 2.x and python 3.x versions
* - Division operator:
*   Integer division in python 2.x outputs integer values where as in python 3.x float value is output.
* - Print function
*   Print function in python 2.x don't need parenthesis, but in 3.x print(some string) should be used.
* - Unicode
*   In Python 2.x, implicit string type is ASCII. But in Python 3.x implicit string type is Unicode.
* - xrange
*   xrange() of Python 2.x doesn’t exist in Python 3.x. In Python 2.x,range returns a list i.e. range(3) returns [0, 1, 2] 
    while xrange returns a xrange object i. e., xrange(3) returns iterator object which work similar to Java iterator and 
    generates number when needed.
*   In Python 3.x, the range function now does what xrange does in Python 2.x, so to keep our code portable, we might want 
    to stick to using range instead. So Python 3.x’s range function is xrange from Python 2.x.

### Code to display python version:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/ICP1/screenshots/1.PNG)

### 2.i. Code that reverses the order of first and last names of user:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/ICP1/screenshots/q2a.PNG)

### 2.ii. Code to compute Quotient and Reminder for given numbers:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/ICP1/screenshots/q2b.PNG)

### 3. Code for random digit- guess digit matching:

### Lower than random digit:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/ICP1/screenshots/q3low.PNG)

### Equal to random digit:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/ICP1/screenshots/q3eq.PNG)

### Higher than random digit:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/ICP1/screenshots/q3hig.PNG)