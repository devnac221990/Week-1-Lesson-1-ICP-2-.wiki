**Question 1**

Write a program, which reads weights (lbs.) of N students into a list and convert these weights to kilograms in a separate list using:
1) Loops and
2) List comprehensions
N: No of students (Read input from user)
Ex: 	L1: [150,155, 145, 148]
Output: [68.03, 70.3, 65.77, 67.13]

**Problem Solution:**
1. The weight list will be created by taking the range of values from the user.
2. After receiving the input in pounds, the weight of students will be converted into kilograms
3. The final output result will be in kilograms

**Problem Description**
1. The program starts with the syntax of getting input from the user for total number of students the weights for which needs to be converted from pounds to kilograms.
2. The input syntax will ask the user to enter the values
3. after getting the input from the user the range will be set for number of students.
4. After running a loop to enter different values a list will be created.
5. the weights in the list need to converted into kilograms.
6. In the final step the formula to convert weight into kilograms is written converting the weights of students into kilograms.

**Source Code/ Program**

weightlist = []
N = int(input("total number of students:"))
for i in range(0, N):
    print("Enter weight in lbs", i , ":")
    weight = int(input())
    weightlist.append(weight)
print("weight list is", weightlist)
kilo = [item/2.2 for item in weightlist]
print (kilo)

**Result**

weightlist = []
N = int(input("total number of students:"))
for i in range(0, N):
    print("Enter weight in lbs", i , ":")
    weight = int(input())
    weightlist.append(weight)
print("weight list is", weightlist)
kilo = [item/2.2 for item in weightlist]
print (kilo)

**Program 2** 

Write a program that returns every other char of a given string starting with first using a function named “string_alternative”
Str = “Good evening”
Output: Go vnn
Note: You need to create a function named “string_alternative” for this program and call it from main function.

**Problem Solution**
1.In the given string we need to remove alternate characters.
2. By using the format of slice notation [start:stop:step] the operation will be performed.
3. The resulting output will show the string of alternate characters.

**Problem Description**

1. A given string consists of the following words "Good Evening"
2. The goal is to remove alternate characters and print the final output
3. By creating a string_alternative function nfor this program and calling it from the main function
4. We will use the format of slice notation that is [start:stop:step]. The slicing notation as mentioned [::2] will tell Python to step through the string by 2's and this will return every alternate character as the output.

**Source Code/ Program:**

str = "Good evening"
string_alternative = str [::2]
print(string_alternative)

**Result:**
"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/ICP Day 2 - Program 2.py"
Go vnn

Process finished with exit code 0

**Program 3:**

Write a python program to find the wordcount in a file for each line and then print the output. Finally store the output back to the file.
       Input: a file includes two line
       Python Course
       Deep Learning Course 
       Output:
       Python: 1
	Course: 2
	Deep: 1
       Learning: 1
Note: Your program should work for any number of lines. 

**Problem Solution:**
1. We need to import a file from the desktop and the copy the path of the file(location from where the files has to be read).
2. The goal is to import a text file and run a word count for the words in the string to check the frequency or occurrence of the word in the string. 
3. After printing the wordcount, the next step is to write the file consisting of the result.

**Problem Description**
1. to import a file from a particular location on the computer as a text file.
2. we will define a sequence of characters that will define a search pattern
3. We will write command that would return all the words with the number of characters in the file
4. we will use the dict() function which will give the key-value pairs in the uploaded text file. 
5. The next command will read the number of lines in the file
3. A for loop is used to read through each line in the file.
4. Every line in the text file is split into a list of words individually using split().
5. The number of words in each line is counted and the count variable is incremented.
6. The number of different words in the file is printed.
7. After printing the number of each type of words, the next step is to write a file where the reult of count words can be seen.
8. This is done by using a write file syntax.
9. the write file will show the number of words in a text file format and saved in the file.
 

**Program/ Source Code**

def capitalize(word):
    if word.isalpha():
        word=word.lower()
        word=word[0].upper() + word[1:]
    return word
wordcount=dict()
file = open('D:\python100.txt','r') # to give file reference
lines = file.readlines() # read content of file
file.close()
filteredtext=''
for line in lines:
    if line!='\n':
        filteredtext+=(line.replace('\n',''))

print(filteredtext)

filteredtext = filteredtext.split(' ')
for word in filteredtext:
    capitalized=capitalize(word)
    if capitalized in wordcount:
        wordcount[capitalized]+=1
    else:
        wordcount[capitalized]=1

print(wordcount)

writefile = open('writefile.txt', 'w')
for keys in wordcount:
    writefile.write("{}:{}".format(keys,wordcount[keys]))
writefile.close()

**Result**


"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/ICP Day 2 - Program 3 lesson 1.2.py"
Python courseDeep learning courseMachine learning
{'Python': 1, 'Coursedeep': 1, 'Learning': 2, 'Coursemachine': 1}

Process finished with exit code 0


