                                              # Lab Assignment 1

**Author** : Chaitanya Kumar Peravalli
**Configuration** 
  * Version: Python 3.6.4
  * IDE: PyCharm 

**Objective 1:** To write a program in python that validates string against given database rules

**Input** : String ex: "chaitu@!8768A"
**Output** : result Met all criteria

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/1.1.2.png)

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/1.1.3.png)

**Implementation**:
Traverse through each character in a given String and its ASCII value is compared. Each rule is identified using a flag and corresponding flag is changed to 1 if value lies in ASCII range.

**Code snippets**:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/1.1.1.png)

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/1.1.4.png)

**Limitation** : None

**Objective 2:** To Write a Python function that accepts a sentence of words from user and display the following:
                *  a)Middle word
                *  b)Longest word in the sentence
                *  c)Reverse all the words in sentence

**Input** : "She sells sea shells on the sea shore"
**Output** : 
           Middle Words: [shells, on]
           LongestWord: shells
           Sentence with reverse words:
           ehS slles aes sllehs no eht aes erohs 

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/ass1.2.PNG)

**Implementation**:
It contains 3 functions, getMiddleWord(),getLongestWord(),reverseWords() each accepting list as an input and return result. Implementation details of each function are as follows:

_getMiddleWord:_ If list length is divisible by 2, middle item and its previous item are added to new list and returns new list.

_getLongestWord:_ First word in given list(i.e. list[0]) is initially considered max. Then each word in a list from list[1] is compared with max. If max is less then current word length, max is updated to current word index. Finally, word at item[max] is returned.

_reverseWords:_ Each word in a list is reversed and updated inplace.

**Code snippets**:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/la1.2.1.PNG)

**Limitation** : None

**Objective 3:** To write a Python program that finds triplets in the list whose sum is zero

**Input** : list of integers ex: [1,3,-6,4,-1,2,8,-2,9]
**Output** : Triplets whose sum is zero
             (3, -1, -2)
             (-6, 4, 2)
             (-6, 8, -2)

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/la1.3.PNG)

**Implementation**: 
This programs checks sum of elements in brute force method. for each element in a list we will use all possible combinations of other two elements without repetition. If sum of each combination is zero and the triplet is not already in output list, it is add. finally print list of tuples.

**Code snippets**:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/la1.3%20snipp.PNG)

**Limitation** : None

**Objective 4:** To write a program that finds common and uncommon elements in given two lists

**Input** : Two lists. one for each class. Ex: ["jane","ash","valli","nishi","kishi"] ["ash","valli","nishi"]
**Output** : prints common and uncommon students.
             Common students: 
             ash
             valli
             nishi
 
             Not Common students: 
             jane
             kishi

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/lab1.4.in.PNG)

**Implementation**: Two empty lists are created one of common students and other for uncommon students.
Iterates over each student in list python and add to commonlist, if current student is present in list webApplication else add in uncommon list. Finally print both lists.

**Code snippets**:

![](https://github.com/Chaitanyaperavali/python-deeplearning/blob/master/Lab1/docs/lab1.4.PNG)

**Limitation** : None

**References:**
