# Python_Programming

Python 3.14.7 (tags/v3.14.7:823f032, Aug  5 2026, 10:51:32) [MSC v.1944 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello Word")
Hello Word
>>> #Taking input from the user.
>>> name=input("Enter you name:")
Enter you name:Satish kumar
>>> print("Hello :"+name)
Hello :Satish kumar
>>> print(type(name))
...
...
<class 'str'>
>>> #Taking input from the user as integer.
>>> num=input("Enter the Number");
Enter the Number
>>> num=input("Enter the Number:");
Enter the Number:3
>>> print(num)
3
>>> print(type(num))
<class 'str'>
>>> #Use The type Casting Method to Change by default data type to write data type
>>> #Use The type Casting Method to Change by default data type ('str') :- Enter the any data type to write data type
>>> num=int(input("Enter The Value:);
  File "<python-input-12>", line 1
    num=int(input("Enter The Value:);
                  ^
SyntaxError: unterminated string literal (detected at line 1)
>>> num=int(input("Enter The Value:"));
Enter The Value:5
>>> print(num)
5
>>> print(type(num))
<class 'int'>
>>> num=float(input("Enter The Value:"));
Enter The Value:7
>>> print(type(num))
<class 'float'>
>>> print(num)
7.0
>>> num=bool(input("Enter The Value:"));
Enter The Value:8
>>> print(num)
True
>>> print(type(num))
<class 'bool'>
>>> num=bool(input("Enter The Value:"));
Enter The Value:
>>> print(num)
False
>>> print(type(num))
<class 'bool'>
>>>
>>>
>>>
>>> #int
>>> age=32
>>> print(age)
32
>>> print(type(age))
<class 'int'>
>>>
>>> #float
>>> weight=72.43
>>> print(weight)
72.43
>>> print(type(weight))
<class 'float'>
>>>
>>>
>>> #string
>>> name="Satish"
>>> print(namre)
Traceback (most recent call last):
  File "<python-input-41>", line 1, in <module>
    print(namre)
          ^^^^^
NameError: name 'namre' is not defined. Did you mean: 'name'?
>>> print(name)
Satish
>>> print(type(name))
<class 'str'>
>>>
>>>
>>> #boolean
>>>
>>> is_boy=true
Traceback (most recent call last):
  File "<python-input-48>", line 1, in <module>
    is_boy=true
           ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?
>>> is_boy=true;
Traceback (most recent call last):
  File "<python-input-49>", line 1, in <module>
    is_boy=true;
           ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?
>>> is_boy=True;
>>> print(is_boy)
True
>>> print(type(is_boy))
<class 'bool'>
>>>
>>>
>>> #Dictionary
>>>
>>> dict1={"name":"varun","branch":"CS&E"}
>>> print(dict1)
{'name': 'varun', 'branch': 'CS&E'}
>>>
>>> print(dict1["branch"])
CS&E
>>>
>>> #Tuple
>>> tup=(10,20,30,40,50,60,70,80,90)
>>> print(tup)
(10, 20, 30, 40, 50, 60, 70, 80, 90)
>>> print(type(tup))
<class 'tuple'>
>>>
>>> #set
>>>
>>> set={10,20,30,40,50,60,70,80,90}
>>> print(set)
{70, 40, 10, 80, 50, 20, 90, 60, 30}
>>> print(type(set))
<class 'set'>
>>>
>>> #None
>>>
>>> house_no=NONE
Traceback (most recent call last):
  File "<python-input-75>", line 1, in <module>
    house_no=NONE
             ^^^^
NameError: name 'NONE' is not defined. Did you mean: 'None'?
>>> house_no=None
>>> print(house_no)
None
>>> print(type(house_no))
<class 'NoneType'>
>>>
>>>
>>> #complex
>>>
>>> com=1+3j;
>>> print(com)
(1+3j)
>>> print(typeof(com))
Traceback (most recent call last):
  File "<python-input-85>", line 1, in <module>
    print(typeof(com))
          ^^^^^^
NameError: name 'typeof' is not defined. Did you mean: 'type'?
>>> print(type(com))
<class 'complex'>
>>>
>>> #range
>>>
>>> num=range(1,5)
>>> print(num)
range(1, 5)
>>> print(type(num))
<class 'range'>
>>>
>>>
>>> #byte & bytearray
>>>
>>> byte=bytes([65,66,67])
>>> print(byte)
b'ABC'
>>> print(type(byte))
<class 'bytes'>

##Typecasting

Python 3.14.7 (tags/v3.14.7:823f032, Aug  5 2026, 10:51:32) [MSC v.1944 64 bit (AMD64)] on win32
>>> num1=input("Entre first Number:")
Entre first Number:54
>>> num2=input("Entre first Number:")
Entre first Number:25
>>> print(num1+num2)
5425
>>> num1=int(input("Entre first Number:"))
Entre first Number:52
>>> num2=int(input("Entre first Number:"))
Entre first Number:54
>>> print(num1+num2)
106
>>> num=20
>>> num1=20
>>> num2=50
>>> num2=50.2
>>> print(num1+num2)
70.2
>>> a=11
>>> f=float(a)
>>> print(a)
11
>>> print(f)
11.0
>>> f=hex(a)
>>> print(f)
0xb
>>> f=oct(a)
>>> print(f)
0o13
>>> f=bin(a)
>>> print(f)
0b1011
>>> char='A'
>>> e
>>> e=ord(char)
>>> print(e)
65
>>> e=65
>>> char=char(e)print

>>> print(e)
65


>>> ##Escape character:-
>>> print('I' ll call your latter)
  File "<python-input-1>", line 1
    print('I' ll call your latter)
          ^^^^^^
SyntaxError: invalid syntax. Perhaps you forgot a comma?
>>> print('I\' ll call your latter)
  File "<python-input-2>", line 1
    print('I\' ll call your latter)
          ^
SyntaxError: unterminated string literal (detected at line 1); perhaps you escaped the end quote?
>>> print('I\' ll call your latter')
I' ll call your latter
>>> print("Prepare will for"Gate2027" exam)
  File "<python-input-4>", line 1
    print("Prepare will for"Gate2027" exam)
                                    ^
SyntaxError: unterminated string literal (detected at line 1)
>>> print("Prepare will for \"Gate2027\" exam")
Prepare will for "Gate2027" exam
>>> a="Hello \\ Smaasher|"
>>> print(a)
Hello \ Smaasher|
>>> a="Hello \ Smaasher|"
<python-input-8>:1: SyntaxWarning: "\ " is an invalid escape sequence. Such sequences will not work in the future. Did you mean "\\ "? A raw string is also an option.
>>> a="Hello \n Smaasher|"
>>> print(a)
Hello
 Smaasher|
Hell Smaasher|
>>> a="Hello \t Smaasher|"
>>> print(a)
Hello    Smaasher|
>>> a="Hello \t\t Smaasher|"
>>> print(a)
Hello            Smaasher|
>>> x="No_benfit_of_study\r Huge_benfits";
>>> print(x)
 Huge_benfitsstudy
>>>
>>> ### Logical Operator
>>> >>> a=True
>>> b=False
>>> if not a:
...     print("My name is a")
... if not b:
...     print("My name is b")
...
...
My name is b
>>> >>>
>>> a=False
>>> b=True
>>> if not a:
...     print("My name is a")
... if not b:
...     print("My name is b")
...
My name is a


>>> age=15
>>> income=20000
>>> if age >=18 or income >=15000:
...     print("eligible for the loan")
... else:
...     printf("Not eligible for thr loan")
...
eligible for the loan
>>
>>>>> age=17
>>> income=200
>>> if age >=18 or income >=15000:
...     print("eligible for the loan")
... else:
...     print("Not eligible for thr loan")
..
Not eligible for thr loan

### Identity Operator
>>> x=10
>>> y=10
>>> print(x is y)
True
>>> z=x
>>> print(z is x)
True
>>> print(id(x))
140731971134872
>>> print(id(y))
140731971134872
>>> print(id(z))
140731971134872
>>
>>>>> str2="Hii"
>>> str1="Hii"
>>> print(str1 is str2)
True


>>> list1=[10,20,30]
>>> list2=[10,20,30]
>>> print(list1 is list2)
False
>>> print(id(list1))
1909917596160
>>> print(id(list2))
1909917596032
>>>

>>> Membership Operator:-
>>> >>> list1=[1,2,3,4,5]
>>> 1 in list1
True
>>> 10 in list1
False
>>> 10 not in list1
True

>>> if name in reg_usr:
...     print("Access granted.Welcome br");
... else:
...     print("Access denied.you are not registered.");
...
KeyboardInterrupt
>>> reg_usr=["varun","ravi","amrit","nitin"]
>>> name=input("enter your name:")
enter your name:ram
>>> if name in reg_usr:
...     print("Access granted.Welcome br");
... else:
...     print("Access denied.you are not registered.");
...
Access denied.you are not registered.
>>> name=input("enter your name:")
enter your name:ravi
>>> if name in reg_usr:
...     print("Access granted.Welcome br");
... else:
...     print("Access denied.you are not registered.");
...
Access granted.Welcome br

>>> first_string='hello, World |'
>>> print(first_string)
hello, World |
>>> first_string[1]
'e'
>>> first_string[2]
'l'
>>> first_string[3]
'l'
>>> first_string[3]="o"
Traceback (most recent call last):
  File "<python-input-16>", line 1, in <module>
    first_string[3]="o"
    ~~~~~~~~~~~~^^^
TypeError: 'str' object does not support item assignment
>>> first_string[1:4]
'ell'
>>> len(first_string)
14
>>> list1=[1,2,3,4,5]
>>> list1[1]=50
>>> print(list1)
[1, 50, 3, 4, 5]
>>> string1='Hello';
>>> string2='World';
>>> string=string1+string2;
>>> print(string)
HelloWorld
>>> string=string1+''+string2;
>>> print(string)
HelloWorld
>>> string=string1+' '+string2;
>>> print(string)
Hello World
>>> string1='Hello';
>>> string2=20
>>> string=string1+' '+string2;
Traceback (most recent call last):
  File "<python-input-32>", line 1, in <module>
    string=string1+' '+string2;
           ~~~~~~~~~~~^~~~~~~~
TypeError: can only concatenate str (not "int") to str
>>> string2='20'
>>> string=string1+' '+string2;
>>> print(string)
Hello 20
>>> string2=str(20)
>>> string=string1+' '+string2;
>>> print(string)
Hello 20
>>> first='Varun';
>>> last='Singla';
>>> age=33
>>> print('My First name is first & last name is last & age is age')
My First name is frist & last name is last & age is age
>>> print(f'My First name is first & last name is last & age is age')
My First name is frist & last name is last & age is age
>>> print(f'My First name is {first} & last name is {last} & age is {age}')
My First name is Varun & last name is Singla & age is 33


## String slicing....   


>>> string="Gate Smashers".
>>> print(string)
Gate Smashers
>>> substr1=string[5:10]
>>> print(substr1)
Smash
>>> substr2=string[5:]
>>> print(substr2)
Smashers
>>> substr3=string[:10]
>>> print(substr3)
Gate Smash
>>> substr4=string[:]
>>> print(substr4)
Gate Smashers
>>> substr5=string[-8:-3]
>>> print(substr5)
Smash
>>> substr6=string[5::2]
>>> print(substr6)
Sahr
>>> substr7=string[::-1]
>>> print(substr7)
srehsamS etaG
>>> substr8=string[5:12]
>>> print(substr8)
Smasher
>>> substr9=string[5:12].upper()
>>> print(substr9)
SMASHER
>>


##List Data Types.....

>> list1=[20,55,"Hello World"]
>>> print(list1)
[20, 55, 'Hello World']
>>> list1=[20,5.5,"Hello World"]
>>> print(list1)
[20, 5.5, 'Hello World']
>>> list2=[['varun',1989],['Ravinder',1990],['Amrit',1991]]
>>> print(list2)
[['varun', 1989], ['Ravinder', 1990], ['Amrit', 1991]]
>>> list1=[20,5.5,"Hello World"]
>>> list[0]
list[0]
>>> list1[0]
20
>>> list1[2]
'Hello World'
>>> list1[5]
Traceback (most recent call last):
  File "<python-input-10>", line 1, in <module>
    list1[5]
    ~~~~~^^^
IndexError: list index out of range
>>> list1[-1]
'Hello World'
>>> list1[n-1]
Traceback (most recent call last):
  File "<python-input-12>", line 1, in <module>
    list1[n-1]
          ^
NameError: name 'n' is not defined
>>> list1[-n]
Traceback (most recent call last):
  File "<python-input-13>", line 1, in <module>
    list1[-n]
           ^
NameError: name 'n' is not defined
>>> list1[2]
'Hello World'
>>> list1[2]="Radhe Radhe"
>>> print(list1)
[20, 5.5, 'Radhe Radhe']

## Concatenation.
>>> list1=[1,3,5,7,9]
>>> list2=[2,4,6,8,10]
>>> list1+list2
[1, 3, 5, 7, 9, 2, 4, 6, 8, 10]
>>> 
>>> ## Repetion:-
>>> list1=['Hello']
>>> list1*5
['Hello', 'Hello', 'Hello', 'Hello', 'Hello']
>>> 
>>## Membership
>>> list1=['varun','ravinder','amrit']
>>> 'Amrit' in list1
False
>>> 'amrit' in list1
True
>>> 'Nitin' in list1
False


## List Function

>>> list1=[]10,20,30,40,50]
  File "<python-input-0>", line 1
    list1=[]10,20,30,40,50]
                          ^
SyntaxError: unmatched ']'
>>> list1=[10,20,30,40,50]
>>> lin(list1)
Traceback (most recent call last):
  File "<python-input-2>", line 1, in <module>
    lin(list1)
    ^^^
NameError: name 'lin' is not defined. Did you mean: 'bin'?
>>> len(list1)
5
>>> list1=list()
>>> list1
[]
>>> str1='aeiou'
>>> list1=list(str1)
>>> list1
['a', 'e', 'i', 'o', 'u']
>>> list1=[10,20,30,40,50]
>>> list1.append(50)
>>> list1
[10, 20, 30, 40, 50, 50]
>>> list1.append(60)
>>> list1
[10, 20, 30, 40, 50, 50, 60]
>>> list1.append([70,80],["RAM"])
Traceback (most recent call last):
  File "<python-input-14>", line 1, in <module>
    list1.append([70,80],["RAM"])
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^
TypeError: list.append() takes exactly one argument (2 given)
>>> list1.append([70,80])
>>> list1
[10, 20, 30, 40, 50, 50, 60, [70, 80]]
>>> list1=[10,20,30]
>>> list2=[40,50]
>>> list1.extend(list2)
>>> list1
[10, 20, 30, 40, 50]
>>> list1.insert(2,35)
>>> list1
[10, 20, 35, 30, 40, 50]
>>> list1.insert(0,5)
>>> list1
[5, 10, 20, 35, 30, 40, 50]
>>> list1=[10,20,30,40,50,10,20,35,45,55]
>>> list1.count(10)
2
>>> list1.count(0)
0
>>> list1.count(90)
0
>>> list1.index(20)
1
>>> list1.index(90)
Traceback (most recent call last):
  File "<python-input-30>", line 1, in <module>
    list1.index(90)
    ~~~~~~~~~~~^^^^
ValueError: list.index(x): x not in list
>>> list1.index(23)
Traceback (most recent call last):
  File "<python-input-31>", line 1, in <module>
    list1.index(23)
    ~~~~~~~~~~~^^^^
ValueError: list.index(x): x not in list
>>> list1.remove(20)
>>> list1
[10, 30, 40, 50, 10, 20, 35, 45, 55]
>>> list1.remove(90)
Traceback (most recent call last):
  File "<python-input-34>", line 1, in <module>
    list1.remove(90)
    ~~~~~~~~~~~~^^^^
ValueError: list.remove(x): x not in list
>>> list1.pop(3)
50
>>> list1.pop(3)60
  File "<python-input-36>", line 1
    list1.pop(3)60
                ^^
SyntaxError: invalid syntax
>>> list1.pop()60
  File "<python-input-37>", line 1
    list1.pop()60
               ^^
SyntaxError: invalid syntax
>>> list1.pop()90
  File "<python-input-38>", line 1
    list1.pop()90
               ^^
SyntaxError: invalid syntax
>>> list1.pop()45
  File "<python-input-39>", line 1
    list1.pop()45
               ^^
SyntaxError: invalid syntax
>>> list1
[10, 30, 40, 10, 20, 35, 45, 55]
>>> list1.pop()30
  File "<python-input-41>", line 1
    list1.pop()30
               ^^
SyntaxError: invalid syntax
>>> list1.pop() 30
  File "<python-input-42>", line 1
    list1.pop() 30
                ^^
SyntaxError: invalid syntax
>>> list1.POP() 30
  File "<python-input-43>", line 1
    list1.POP() 30
                ^^
SyntaxError: invalid syntax
>>> list1.reverse()
>>> list1
[55, 45, 35, 20, 10, 40, 30, 10]
>>> list1.reverse()
>>> list1
[10, 30, 40, 10, 20, 35, 45, 55]
>>> list1=['varun','ravinder','amrit']
>>> list1.reverse()
>>> list1
['amrit', 'ravinder', 'varun']
>>> list1.sort()
>>> list1
['amrit', 'ravinder', 'varun']
>>> list1=[10,20,30,40,50,10,20,35,45,55]
>>> list1.sort(reverse=true)
Traceback (most recent call last):
  File "<python-input-54>", line 1, in <module>
    list1.sort(reverse=true)
                       ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?
>>> list1.sorted(list1)
Traceback (most recent call last):
  File "<python-input-55>", line 1, in <module>
    list1.sorted(list1)
    ^^^^^^^^^^^^
AttributeError: 'list' object has no attribute 'sorted'. Did you mean: 'sort'?
>>> list1
[10, 20, 30, 40, 50, 10, 20, 35, 45, 55]
>>> min(list1)
10
>>> max(list1)
55
>>> sum(list1)
315

## Dictionaries Data types

>>> dict1={}
>>> print(dict1)
{}
>>> print(dict1.get(1))
None
>>> dict1={1:'Varun',2:'Ravi',3:'Nitin'}
>>> print(dict1)
{1: 'Varun', 2: 'Ravi', 3: 'Nitin'}
>>> print(dict1.get(1))
Varun
>>> print(dict1.get(3))
Nitin

## if else elif in Python

>>> ##if statement
>>> age=int(input("Enter Your age:"))
Enter Your age:34
>>> if age >18:
...     print("You Can Apply for lincense")
... print("Speed thrills but kills")
...
You Can Apply for lincense
Speed thrills but kills
>>> age=int(input("Enter Your age:"))
Enter Your age:12
>>> if age >18:
...     print("You Can Apply for lincense")
... print("Speed thrills but kills")
...
Speed thrills but kills
>>> ## if..else statement
>>> age = int(input("Enter your age:"))
Enter your age:12
>>> if age>18:
...     print("You can apply for licence:")
... else:
...     print("Itani jaldi bhi kya hai")
...
...
Itani jaldi bhi kya hai
>>> 19
19
>>>
>>> age = int(input("Enter your age:"))
Enter your age:19
>>> if age>18:
...     print("You can apply for licence:")
... else:
...     print("Itani jaldi bhi kya hai")
...
You can apply for licence:
>>> ## if ......elif ...else statement
>>> 
>>> handsome="true"
>>> good_salary="true"
>>> if handsome=="true" and good_salary=="true":
...     print("you will marry with a super model")
... elif handsome !="true" and good_salary =="true":
...     print("you wiil marry with a beautiful girl")
... elif handsome =="true" and good_salary == "true":
...     print("We will marry with a girl")
... else:
...     print("Bhagwan Bharose!!")
...
you will marry with a super model
>>> handsome="false"
>>> if handsome=="true" and good_salary=="true":
...     print("you will marry with a super model")
... elif handsome !="true" and good_salary =="true":
...     print("you wiil marry with a beautiful girl")
... elif handsome =="true" and good_salary == "true":
...     print("We will marry with a girl")
... else:
...     print("Bhagwan Bharose!!")
...
you wiil marry with a beautiful girl
>>> handsome="true"
>>> good_salary="false"
>>> if handsome=="true" and good_salary=="true":
...     print("you will marry with a super model")
... elif handsome !="true" and good_salary =="true":
...     print("you wiil marry with a beautiful girl")
... elif handsome =="true" and good_salary == "true":
...     print("We will marry with a girl")
... else:
...     print("Bhagwan Bharose!!")
...
Bhagwan Bharose!!
>>> handsome="false"
>>> good_salary="false"
>>> if handsome=="true" and good_salary=="true":
...     print("you will marry with a super model")
... elif handsome !="true" and good_salary =="true":
...     print("you wiil marry with a beautiful girl")
... elif handsome =="true" and good_salary == "true":
...     print("We will marry with a girl")
... else:
...     print("Bhagwan Bharose!!")
...
Bhagwan Bharose!!

**Nested if**

>>> age=17
>>> own_car="false"
>>> #outer if statement
>>> if (age >= 18):
...     #inner if statement
...     if(own_car=="true"):
...         print("Drive your car")
...         # inner else statement
...     else:
...         print("Work hard & Purchase a new car")
... #outer else statement
... else:
...     print("Phale bade to ho jao")
...
Phale bade to ho jao
>>> age=18
>>> if (age >= 18):
...     #inner if statement
...     if(own_car=="true"):
...         print("Drive your car")
...         # inner else statement
...     else:
...         print("Work hard & Purchase a new car")
... #outer else statement
... else:
...     print("Phale bade to ho jao")
...
Work hard & Purchase a new car
>>> own_car="true"
>>> age=18
>>> if (age >= 18):
...     #inner if statement
...     if(own_car=="true"):
...         print("Drive your car")
...         # inner else statement
...     else:
...         print("Work hard & Purchase a new car")
... #outer else statement
... else:
...     print("Phale bade to ho jao")
...
Drive your car
>>> age=12
>>> if (age >= 18):
...     #inner if statement
...     if(own_car=="true"):
...         print("Drive your car")
...         # inner else statement
...     else:
...         print("Work hard & Purchase a new car")
... #outer else statement
... else:
...     print("Phale bade to ho jao")
...
Phale bade to ho jao
>>>

**Loop** 

**For Loop**

>>> colors=["blue","black","green","gray"]
>>> for i in colors:
...     print(i)
...
blue
black
green
gray
>>>> for i in range(4):
...     x=int(input("Please Enter a Number between 1 and 100:"))
...     if 1<= x <=100:
...         print("valid no",x)
...     else:
...         print("Invalid number. Try again.")
...
Please Enter a Number between 1 and 100:76
valid no 76
Please Enter a Number between 1 and 100:100
valid no 100
Please Enter a Number between 1 and 100:101
Invalid number. Try again.
Please Enter a Number between 1 and 100:0
Invalid number. Try again.
>>>
>>> 
**While Lopp**

>>> i=1
>>> while i<5:
...     print(i)
...     i+=1
...
1
2
3
4


>>> while not (1 <=x<= 100):
...     x=int(input("Please enter a number between 1 and 100 :" ))
... print("Valid no",x)
...
Valid no 65


>>> while True:
...     print(" The Value of i is ", i)
...     i+=1
...     if i>0:
...         break
>>> 
...
 The Value of i is  0


**Break Statement**

>>> list1=range(8)
>>> for x in list1:
...     if(x==4):
...         break
...     print(x)
...
0
1
2
3

>>> name=input()
satish kumar
>>> for x in name:
...     if(x==' '):
...         break
...     print(x,end=' ')
...
...
s a t i s h >>>


>>> items=[1,2,3,4,5,6,7,8,9]
>>> target=3
>>>
>>> for item in items:
...     if item==target:
...         print('Item found:',item)
...         break
...
Item found: 3


**Continue**
>>> for x in list1:
...     if(x==4):
...         continue
...     print(x)
...
0
1
2
3
5
6
7
>>> name=input()
satish kumar
>>> for x in name:
...     if(x==' '):
...         continue
...     print(x,end=' ')
...
s a t i s h k u m a r >>>





>>> age=int(input())
19
>>> if age>18 and age <28:
...     print("You are welcome")
...
You are welcome


**Introducation to NumPy**

>>> import numpy as np
>>> list1 = [10,20,30,40,50]
>>> array1=np.array(list1)
>>> print(array1)
[10 20 30 40 50]
>>> print(type(array1))
<class 'numpy.ndarray'>
>>> import numpy as np
>>> array1=np.arange(1,8)
>>> print(array1)
[1 2 3 4 5 6 7]
>>> print(type(array1))
<class 'numpy.ndarray'>
>>> import numpy as np
>>> list1=[[10,20,30],[40,50,60],[70,80,90]]
>>> array1=np.array(list1)
>>> print(array1)
[[10 20 30]
 [40 50 60]
 [70 80 90]]
>>> array1=np.arange(11,17).reshape((2,3))
>>> print(array1)
[[11 12 13]
 [14 15 16]]
>>> array1=np.zeros(4)
>>> print(array1)
[0. 0. 0. 0.]
>>> array1=np.zeros(4,2)


>>> array1=np.ones(4)
>>> print(array1)
[1. 1. 1. 1.]


**Attributes of NumPy Array**

>>> import numpy as np
>>> list1=[10,20,30,40,50]
>>> array1=np.array(list1)
>>> print(array1)
[10 20 30 40 50]
>>> array1.ndim
1
>>> array1.shape
(5,)
>>> >>> import numpy as np
>>> list1=[[10,20],[30,40],[50,60]]
>>> array1.ndim
1
>>> array1=np.array(list1)
>>> array1.ndim
2
>>> array1.shape
(3, 2)
>>> list1=[[[10,20],[30,40],[50,60]]]
>>> array1=np.array(list1)
>>> array1.ndim
3
>>> array1.shape
(1, 3, 2)



**Indexing in NumPy Array**

>>> import numpy as np
>>> list1=[[10,20],[30,40],[50,60]]
>>> array1.ndim
1
>>> array1=np.array(list1)
>>> array1.ndim
2
>>> array1.shape
(3, 2)
>>> list1=[[[10,20],[30,40],[50,60]]]
>>> array1=np.array(list1)
>>> array1.ndim
3
>>> array1.shape
(1, 3, 2)
>>> import numpy as np
>>> array1=np.array([10,20,30,40,50])
>>> print(array1[0])
10
>>> print(array1[-1])
50
>>> array1=np.array([[10,20,25],[30,40,45],[50,60,65]])
>>> print(array1[1,2])
45
>>> print(array1[0,])
[10 20 25]
>>> print(array1[0,:])
[10 20 25]
>>> print(array1[:,1])
[20 40 60]


**Slicing in Numpy Array**


>>> array1=np.array([10,20,25,30,40,45,50,60,65])
>>> >>> print(array1)
[[10 20 25]
 [30 40 45]
 [50 60 65]]
>>>
>>> print(array1[1:3])
[20 25]
>>> print(array1[1:3:2])
[20]
>>> print(array1[-1:-3:-1])
[65 60]
>>> print(array1[::2])
[10 25 40 50 65]
>>> print(array1[::-1])
[65 60 50 45 40 30 25 20 10]
>>> import numpy as np
>>> array1=np.array([[10,20,25],[30,40,45],[50,60,65]])
>>> print(array1[1,])
[30 40 45]
>>> print(array1[:,1])
[20 40 60]
>>> print(array1[1:3,1:3])
[[40 45]
 [60 65]]
>>> print(array1[:,1:3])
[[20 25]
 [40 45]
 [60 65]]
>>> print(array1[1:3,1])
[40 60]
>>> print(array1[1:3,:1])
[[30]
 [50]]


**Arithematic Oprations On NumPy Arrays**


>>> import numpy as np
>>> x=np.array([[1,2],[3,4]])
>>> y=np.array([[11,12],[13,14]])
>>> z=x+y;
>>> print(z)
[[12 14]
 [16 18]]
>>> z=x-y;
>>> print(z)
[[-10 -10]
 [-10 -10]]
>>> z=x*y;
>>> print(z)
[[11 24]
 [39 56]]
>>> z=x/y
>>> print(z)
[[0.09090909 0.16666667]
 [0.23076923 0.28571429]]
>>> z=x%y
>>> print(z)
[[1 2]
 [3 4]]
>>> z=x//y
>>> print(z)
[[0 0]
 [0 0]]
>>> z=x**y
>>> print(z)
[[        1      4096]
 [  1594323 268435456]]
>>> z=x@y
>>> print(z)
[[37 40]
 [85 92]]


>>> print(z.transpose())
[[37 85]
 [40 92]]

**Sorting In NumPy 2D Array**

>>>import numpy as np
>>>  x=np.array([[70,20,5],[70,50,5],[5,0,45]])
>>> print(x)
[[70 20  5]
 [70 50  5]
 [ 5  0 45]]
>>> y=np.sort(x)
>>> print(y)
[[ 5 20 70]
 [ 5 50 70]
 [ 0  5 45]]
>>> y=np.sort(x,axis=0)
>>> print(y)
[[ 5  0  5]
 [70 20  5]
 [70 50 45]]


**Sorting In NumPy 1D Array**

>>> x=np.array([70,20,5,70,50,5,5,0,45])
>>> y=np.sort(x)
>>> print(x)
[70 20  5 70 50  5  5  0 45]
>>> print(y)
[ 0  5  5  5 20 45 50 70 70]
>>> y=np.argsort(x)
>>> print(y)
[7 2 5 6 1 8 4 3 0]
>>> x=np.array([70,20,5,70,50,5,5,0,45])
>>> x.sort()
>>> print(x)
[ 0  5  5  5 20 45 50 70 70]


**Statistical Operations on 1D Array**


>>> import numpy as np
>>> x=np.array([4,2,3,9,7])
>>> y=np.max(x)
>>> print(y)
9
>>> y=np.min(x)
>>> print(y)
2
>>> y=np.sum(x)
>>> print(y)
25
>>> y=np.mean(x)
>>> print(y)
5.0
>>> y=np.median(x)
>>> print(y)
4.0
>>> y=np.prod(x)
>>> print(y)
1512
>>> y=np.var(x)
>>> print(y)
6.8
>>> y=np.std(x)
>>> print(y)
2.6076809620810595



**How To Create Data Frame In Pandas**

>>> import pandas as pd
>>> std_data=[(1,'Varun',30,'male','CG'),(2,'Satish',25,'male','UP'),(3,'Pankaj',16,'male','Delhi'),(4,'Satayam',18,'ma\
le','HR'),(5,'Shubham',16,'male','PB'),(6,'Pappu',22,'male','CH'),(7,'Surendra',30,'male','MP'),(8,'Virendra',31,'male'\
,'JH')]
>>>
>>> >>> df=pd.DataFrame(std_data,columns=['std_id','name','age','gender','address'])
>>> df
   std_id      name  age gender address
0       1     Varun   30   male      CG
1       2    Satish   25   male      UP
2       3    Pankaj   16   male   Delhi
3       4   Satayam   18   male      HR
4       5   Shubham   16   male      PB
5       6     Pappu   22   male      CH
6       7  Surendra   30   male      MP
7       8  Virendra   31   male      JH
>>> df.tail()
   std_id      name  age gender address
3       4   Satayam   18   male      HR
4       5   Shubham   16   male      PB
5       6     Pappu   22   male      CH
6       7  Surendra   30   male      MP
7       8  Virendra   31   male      JH
>>> df.head()
   std_id     name  age gender address
0       1    Varun   30   male      CG
1       2   Satish   25   male      UP
2       3   Pankaj   16   male   Delhi
3       4  Satayam   18   male      HR
4       5  Shubham   16   male      PB
>>> df.shape
(8, 5)
>>> df.columns
Index(['std_id', 'name', 'age', 'gender', 'address'], dtype='str')
>>> df.size
40
>>> df.dtypes
std_id     int64
name         str
age        int64
gender       str
address      str
dtype: object
>>> df.values
array([[1, 'Varun', 30, 'male', 'CG'],
       [2, 'Satish', 25, 'male', 'UP'],
       [3, 'Pankaj', 16, 'male', 'Delhi'],
       [4, 'Satayam', 18, 'male', 'HR'],
       [5, 'Shubham', 16, 'male', 'PB'],
       [6, 'Pappu', 22, 'male', 'CH'],
       [7, 'Surendra', 30, 'male', 'MP'],
       [8, 'Virendra', 31, 'male', 'JH']], dtype=object)
>>> df.index
RangeIndex(start=0, stop=8, step=1)



>>> import pandas as pd
>>> df=pd.read_csv("C:/Users/Hp/Downloads/student.csv")
>>> df
     Student_id  Age  Gender      Grade Employed
0             1   19    Male  1st Class      yes
1             2   20  Female  2nd Class       no
2             3   18    Male  1st Class       no
3             4   21  Female  2nd Class       no
4             5   19    Male  1st Class       no
..          ...  ...     ...        ...      ...
227         228   21  Female  1st Class       no
228         229   20    Male  2nd Class       no
229         230   20    Male  3rd Class      yes
230         231   19  Female  1st Class      yes
231         232   20    Male  3rd Class      yes

[232 rows x 5 columns]
>>> df['Age']
0      19
1      20
2      18
3      21
4      19
       ..
227    21
228    20
229    20
230    19
231    20
Name: Age, Length: 232, dtype: int64
>>>
>>> >>> df.loc[0]
Student_id            1
Age                  19
Gender             Male
Grade         1st Class
Employed            yes
Name: 0, dtype: object
>>> df.loc[[0,2,4]]
   Student_id  Age Gender      Grade Employed
0           1   19   Male  1st Class      yes
2           3   18   Male  1st Class       no
4           5   19   Male  1st Class       no
>>> df.iloc[0]
Student_id            1
Age                  19
Gender             Male
Grade         1st Class
Employed            yes
Name: 0, dtype: object
>>> df.iloc[[0,2,4]]
   Student_id  Age Gender      Grade Employed
0           1   19   Male  1st Class      yes
2           3   18   Male  1st Class       no
4           5   19   Male  1st Class       no
>>> df.iloc[[0,2,]]
   Student_id  Age Gender      Grade Employed
0           1   19   Male  1st Class      yes
2           3   18   Male  1st Class       no
>>> df.iloc[[0,2]]
   Student_id  Age Gender      Grade Employed
0           1   19   Male  1st Class      yes
2           3   18   Male  1st Class       no
>>
>>>>> import pandas as pd
...
... # 1. Create sample student data
... data = {
...     'Student_ID': [101, 102, 103, 104, 105],
...     'Name': ['Amit Sharma', 'Priya Patel', 'Rohan Das', 'Sana Khan', 'Aniket Verma'],
...     'Age': [18, 19, 18, 20, 19],
...     'Grade': ['1st Class', '2nd Class', '1st Class', '3rd Class', '2nd Class'],
...     'Marks': [85, 72, 90, 55, 68]
... }
...
... # 2. Convert to a Pandas DataFrame
... df = pd.DataFrame(data)
...
... # 3. Save as a CSV file
... df.to_csv('student.csv', index=False)
... print("Successfully created 'student.csv'!")
...
Successfully created 'student.csv'!
>>> df
   Student_ID          Name  Age      Grade  Marks
0         101   Amit Sharma   18  1st Class     85
1         102   Priya Patel   19  2nd Class     72
2         103     Rohan Das   18  1st Class     90
3         104     Sana Khan   20  3rd Class     55
4         105  Aniket Verma   19  2nd Class     68
>>> cf=pd.read_csv('student.csv')
>>> cf
   Student_ID          Name  Age      Grade  Marks
0         101   Amit Sharma   18  1st Class     85
1         102   Priya Patel   19  2nd Class     72
2         103     Rohan Das   18  1st Class     90
3         104     Sana Khan   20  3rd Class     55
4         105  Aniket Verma   19  2nd Class     68
>>>>>
>>>>> >>> cf['Age']
0    18
1    19
2    18
3    20
4    19
Name: Age, dtype: int64
>>> cf=pd.read_csv('student.csv')
>>> cf
   Student_ID          Name  Age      Grade  Marks
0         101   Amit Sharma   18  1st Class     85
1         102   Priya Patel   19  2nd Class     72
2         103     Rohan Das   18  1st Class     90
3         104     Sana Khan   20  3rd Class     55
4         105  Aniket Verma   19  2nd Class     68
>>> cf['Age']
0    18
1    19
2    18
3    20
4    19
Name: Age, dtype: int64
>>> cf[['Name','Age']]
           Name  Age
0   Amit Sharma   18
1   Priya Patel   19
2     Rohan Das   18
3     Sana Khan   20
4  Aniket Verma   19
>>>
>>>>>> cf[cf['Age']>29]
Empty DataFrame
Columns: [Student_ID, Name, Age, Grade, Marks]
Index: []
>>> cf
   Student_ID          Name  Age      Grade  Marks
0         101   Amit Sharma   18  1st Class     85
1         102   Priya Patel   19  2nd Class     72
2         103     Rohan Das   18  1st Class     90
3         104     Sana Khan   20  3rd Class     55
4         105  Aniket Verma   19  2nd Class     68
>>> cf[cf['Age']>19]
   Student_ID       Name  Age      Grade  Marks
3         104  Sana Khan   20  3rd Class     55
>>> cf['PH_No']=[10,20,30,40,50]
>>> cf
   Student_ID          Name  Age      Grade  Marks  PH_No
0         101   Amit Sharma   18  1st Class     85     10
1         102   Priya Patel   19  2nd Class     72     20
2         103     Rohan Das   18  1st Class     90     30
3         104     Sana Khan   20  3rd Class     55     40
4         105  Aniket Verma   19  2nd Class     68     5
>>>
>>>>>> cf=cf.drop(columns=['PH_No'])
>>> cf
   Student_ID          Name  Age      Grade  Marks
0         101   Amit Sharma   18  1st Class     85
1         102   Priya Patel   19  2nd Class     72
2         103     Rohan Das   18  1st Class     90
3         104     Sana Khan   20  3rd Class     55
4         105  Aniket Verma   19  2nd Class     68
>>> cf=cf.rename(columns={'Name':'Std_Name'})
>>> cf
   Student_ID      Std_Name  Age      Grade  Marks
0         101   Amit Sharma   18  1st Class     85
1         102   Priya Patel   19  2nd Class     72
2         103     Rohan Das   18  1st Class     90
3         104     Sana Khan   20  3rd Class     55
4         105  Aniket Verma   19  2nd Class     68
>>> cf=cf.rename(columns={'Age':'Std_Age'})
>>> cf
   Student_ID      Std_Name  Std_Age      Grade  Marks
0         101   Amit Sharma       18  1st Class     85
1         102   Priya Patel       19  2nd Class     72
2         103     Rohan Das       18  1st Class     90
3         104     Sana Khan       20  3rd Class     55
4         105  Aniket Verma       19  2nd Class     68
>>>
>>>>>> cf['PH_No']=[10,20,30,40,50]
>>> cf
   Student_ID      Std_Name  Std_Age      Grade  Marks  PH_No
0         101   Amit Sharma       18  1st Class     85     10
1         102   Priya Patel       19  2nd Class     72     20
2         103     Rohan Das       18  1st Class     90     30
3         104     Sana Khan       20  3rd Class     55     40
4         105  Aniket Verma       19  2nd Class     68     50
>>> del cf['PH_No']
>>> cf
   Student_ID      Std_Name  Std_Age      Grade  Marks
0         101   Amit Sharma       18  1st Class     85
1         102   Priya Patel       19  2nd Class     72
2         103     Rohan Das       18  1st Class     90
3         104     Sana Khan       20  3rd Class     55
4         105  Aniket Verma       19  2nd Class     68
>>> cf.loc[4]=[5,'pinki',28,'1st Class',86]
>>> cf
   Student_ID     Std_Name  Std_Age      Grade  Marks
0         101  Amit Sharma       18  1st Class     85
1         102  Priya Patel       19  2nd Class     72
2         103    Rohan Das       18  1st Class     90
3         104    Sana Khan       20  3rd Class     55
4           5        pinki       28  1st Class     86
>>> cf.loc[4]=[105,'pinki',28,'1st Class',86]
>>> cf
   Student_ID     Std_Name  Std_Age      Grade  Marks
0         101  Amit Sharma       18  1st Class     85
1         102  Priya Patel       19  2nd Class     72
2         103    Rohan Das       18  1st Class     90
3         104    Sana Khan       20  3rd Class     55
4         105        pinki       28  1st Class     86
>>> cf.loc[102,'Std_age']=20
>>> cf
     Student_ID     Std_Name  Std_Age      Grade  Marks  Std_age
0         101.0  Amit Sharma     18.0  1st Class   85.0      NaN
1         102.0  Priya Patel     19.0  2nd Class   72.0      NaN
2         103.0    Rohan Das     18.0  1st Class   90.0      NaN
3         104.0    Sana Khan     20.0  3rd Class   55.0      NaN
4         105.0        pinki     28.0  1st Class   86.0      NaN
102         NaN          NaN      NaN        NaN    NaN     20.0
>>>
>>>>>> cf
     Student_ID     Std_Name  Std_Age      Grade  Marks  Std_age
0         101.0  Amit Sharma     18.0  1st Class   85.0      NaN
1         102.0  Priya Patel     19.0  2nd Class   72.0      NaN
2         103.0    Rohan Das     18.0  1st Class   90.0      NaN
3         104.0    Sana Khan     20.0  3rd Class   55.0      NaN
4         105.0        pinki     28.0  1st Class   86.0      NaN
102         NaN          NaN      NaN        NaN    NaN     20.0
>>> del cf['Std_age']
>>> cf
     Student_ID     Std_Name  Std_Age      Grade  Marks
0         101.0  Amit Sharma     18.0  1st Class   85.0
1         102.0  Priya Patel     19.0  2nd Class   72.0
2         103.0    Rohan Das     18.0  1st Class   90.0
3         104.0    Sana Khan     20.0  3rd Class   55.0
4         105.0        pinki     28.0  1st Class   86.0
102         NaN          NaN      NaN        NaN    NaN
>>> cf.loc[4]=[106,'Ishani',28,'1st Class',86]
>>> cf
     Student_ID     Std_Name  Std_Age      Grade  Marks
0         101.0  Amit Sharma     18.0  1st Class   85.0
1         102.0  Priya Patel     19.0  2nd Class   72.0
2         103.0    Rohan Das     18.0  1st Class   90.0
3         104.0    Sana Khan     20.0  3rd Class   55.0
4         106.0       Ishani     28.0  1st Class   86.0
102         NaN          NaN      NaN        NaN    NaN
>>>
>>>>>> cf=cf.drop
>>> cf
<bound method DataFrame.drop of      Student_ID     Std_Name  Std_Age      Grade  Marks
0         101.0  Amit Sharma     18.0  1st Class   85.0
1         102.0  Priya Patel     19.0  2nd Class   72.0
2         103.0    Rohan Das     18.0  1st Class   90.0
3         104.0    Sana Khan     20.0  3rd Class   55.0
4         106.0       Ishani     28.0  1st Class   86.0
102         NaN          NaN      NaN        NaN    NaN>

**Function**

>>> def function_name(parameters):
...     """
...     Docstring- brief description of the fuction.
...     """
...     #function Body- statements that define what the functon does.
...     #the body can contain one or more statements.
...     return value
...
>>>

>>> >>> def f1():
...     print("Hello")
... f1()
...
Hello


>>> def f1():
...     print("Hello")
...     f1()
... def f2(name):
...     print(name)
... f2('Satish')
...
Satish

>>> def square(x):
...     """
...     This function takes a number as input and returns it square.
...     """
...     return x**2
... x=float(input("Enter a number:"))# Get user input for a number
... out=square(x) # Calculate the square using the function
... print("The squre of",x,"is",out) #Print the result
...
Enter a number:8
The squre of 8.0 is 64.0

**File Handling In Python**

>>> f1=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> f1.read()
'Python Practice File Handling \nConcepts\n\nRadhe Radhe\n'

>>> f1=open('C:/Users/Hp/Desktop/Python_Practice.txt','a')
>>> f1.write("  So Practice it daily")
22
>>> f1.close()
>>>
>>> >>> f1=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> f1.read()
'Python is important for interviews So Practice it daily'


>>> f1=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> f1.read(5)
'Pytho'
>>> f1.read(5)
'n is '
>>> >>> f1.tell()#file Pointer
10
>>> f1.seek(0)#Zero postions
0
>>> f1.tell()#file Pointer
0
>>> f1.seek(15)#Zero postions
15
>>> f1.tell()#file Pointer
15
>>> f1.read(5)
'tant '
>>> 
>>> >>> f1.seek(0)
0
>>> for line in f1:
...     print(line)
...
Python is important for interviews So Practice it daily.

JavaScript is important for interviews So Practice it daily.

Java is important for interviews So Practice it daily

>>> f1=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> f1.readline(200)
'Python is important for interviews So Practice it daily.\n'
>>> f1.readlines()
['JavaScript is important for interviews So Practice it daily.\n', 'Java is important for interviews So Practice it daily']




**read() ,readline() & readlines in Python** 


>>> f=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> f.read()
'Python is important for interviews So Practice it daily.\nJavaScript is important for interviews So Practice it daily.\nJava is important for interviews So Practice it daily'
>>> print(f.read())

>>> f=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> print(f.read())
Python is important for interviews So Practice it daily.
JavaScript is important for interviews So Practice it daily.
Java is important for interviews So Practice it daily
>>> f=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> f.read(5)
'Pytho'
>>> f.read(5)
'n is '
>>> f.read(5)
'impor'
>>> f.tell()
15
>>> f.seek(0)
0
>>> f.tell()
0
>>> f.seek(15)
15
>>> f.tell()
15
>>> f.read(5)
'tant '
>>> f.seek(0)
0
>>> for line in f:
...     print(line)
...
Python is important for interviews So Practice it daily.

JavaScript is important for interviews So Practice it daily.

Java is important for interviews So Practice it daily
>>> f=open('C:/Users/Hp/Desktop/Python_Practice.txt')
>>> f.readline()
'Python is important for interviews So Practice it daily.\n'
>>> f.readline()
'JavaScript is important for interviews So Practice it daily.\n'
>>> f.readlines()
['Java is important for interviews So Practice it daily']
>>> f.seek(0)
0
>>> f.readlines()
['Python is important for interviews So Practice it daily.\n', 'JavaScript is important for interviews So Practice it daily.\n', 'Java is important for interviews So Practice it daily']


**Scoping & Lifetime**

>>> glob='Hi I am GLOBALLY available'
>>> def f1():
...     """
...     Testing Scope & lifetime of a variable
...     """
...     local = " Hi i am locally available"
...     print(local)
...     print(glob)
...
...
>>> f1()
 Hi i am locally available
Hi I am GLOBALLY available
>>> print(glob)
Hi I am GLOBALLY available
>>> print(local)
Traceback (most recent call last):
  File "<python-input-7>", line 1, in <module>
    print(local)
          ^^^^^
NameError: name 'local' is not defined. Did you mean: 'locals'?




**DSA Concepts in Python**



**Insertion Sort**

>>> def insertion(arr1):
...   n=len(arr1)
...
...   for i in range(1,n):
...     key = arr1[i]
...     j=i-1
...     while j>=0 and key < arr1[j]:
...       arr1[j+1] = arr1[j]
...       j-=1
...       arr1[j+1]=key
...
... arr1=[40,30,20,10]
... insertion(arr1)
... print("Sorted array is:",arr1)
...
Sorted array is: [10, 20, 30, 40]
>>> 



  **Selection Sort**

  >>> def selection(arr1):
...     n=len(arr1)
...     for i in range(n-1):
...         mini=i
...         for j in range(i+1,n):
...             if arr1[j]<arr1[mini]:
...                 mini=j
...                 arr1[i],arr1[mini]=arr1[mini],arr1[i]
...
...
... arr1=[24,41,33,42,17]
... selection(arr1)
... print("Sorted array is:",arr1)
...
Sorted array is: [17, 24, 33, 41, 42]
>  
>
>


  **Bubble Sort**

  >>> def bubble(arr1):
...     n=len(arr1)
...     for i in range(n):
...         swapped=False
...         for j in range(0,n-i-1):
...             if arr1[j]>arr1[j+1]:
...                 arr1[j],arr1[j+1]=arr1[j+1],arr1[j]
...                 swapped=True
...         if not swapped:
...             break
... arr1=[10,20,30,40,50]
... bubble(arr1)
... print("Sorted array is:",arr1)
...
Sorted array is: [10, 20, 30, 40, 50]
>>> def bubble(arr1):
...     n=len(arr1)
...     for i in range(n):
...         swapped=False
...         for j in range(0,n-i-1):
...             if arr1[j]>arr1[j+1]:
...                 arr1[j],arr1[j+1]=arr1[j+1],arr1[j]
...                 swapped=True
...         if not swapped:
...             break
... arr1=[1,20,3,40,5]
... bubble(arr1)
... print("Sorted array is:",arr1)
...
Sorted array is: [1, 3, 5, 20, 40]
>  
>
>

**Quick Sort** ( Excute code)

def quick_sort(arr, low, high):
    if low < high:
        pivot = partition(arr, low, high)
        quick_sort(arr, low, pivot)  # For Hoare scheme, pivot element is included in the left half
        quick_sort(arr, pivot + 1, high)

def partition(arr, low, high):
    p = arr[low]  # Choosing the first element as the pivot
    i = low - 1   
    j = high + 1  
    
    while True:
        # Move i right while element is less than pivot
        i += 1
        while arr[i] < p:
            i += 1
            
        # Move j left while element is greater than pivot
        j -= 1
        while arr[j] > p:
            j -= 1
            
        # If pointers cross or meet, return the split index
        if i >= j:
            return j
            
        # Swap out-of-place elements
        arr[i], arr[j] = arr[j], arr[i]

# Driver code to test the implementation
if __name__ == "__main__":
    test_arr = [5, 8, 1, 2, 6, 3, 9]
    print("Original Array:", test_arr)
    quick_sort(test_arr, 0, len(test_arr) - 1)
    print("Sorted Array:  ", test_arr)




  **Merge Sort**


  def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    l_half = arr[:mid]
    r_half = arr[mid:]
    l_half = merge_sort(l_half)
    r_half = merge_sort(r_half)
    return merge(l_half, r_half)

def merge(left, right):
    new = []
    i, j = 0, 0
    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            new.append(left[i])
            i += 1
        else:
            new.append(right[j])
            j += 1  # FIXED: Changed =+1 to +=1
    new.extend(left[i:])
    new.extend(right[j:])
    return new

# Test the code
if __name__ == "__main__":
    test_arr = [5, 8, 1, 2, 6, 3, 9]
    print("Sorted Array:", merge_sort(test_arr))



**Classes & Object in Python**




>>> class employee:
...     def putdata(self):
...         self.id=int(input("enter employee id : "))
...         self.name=input("enter employee name : ")
...
...         self.salary=float(input("Enter employee salary : "))
...     def display(self):
...         print("Employee id:",self.id)
...         print("Employee name:",self.name)
...         print("Employee Salary:",self.salary)
... a=employee()
... a.putdata()
... a.display()
...
enter employee id : 101
enter employee name : Satish kumar
Enter employee salary : 2500000
Employee id: 101
Employee name: Satish kumar
Employee Salary: 2500000.0



>>> class first:
...    x=50
... obj=first()
... print(obj.x)
...
50



>>> class student:
...    def __init__(self,my_roll,my_name,my_marks):
...       self.rollno=my_roll
...       self.name=my_name
...       self.marks=my_marks
...
...    def average(self):
...       return sum(self.marks)/len(self.marks)
...
... first_student=student(1,'Varun',[50,60,70,80,90])
... print(first_student.name)
... print(first_student.average())
...
Varun
70.0

**Constructors In Python**

 class faculty:  #method1
...     def putdata(self):
...         self.id=int(input("enter faculty id : "))
...         self.name=input("enter name : ")
...
...         self.salary=float(input("Enter faculty salary : "))
...     def display(self):
...         print("Faculty  id:",self.id)
...         print("Faculty name:",self.name)
...         print("Faculty Salary:",self.salary)
... a=faculty()
... a.putdata()
... a.display()
...
enter faculty id : 25
enter name : Ram
Enter faculty salary : 225555
Faculty  id: 25
Faculty name: Ram
Faculty Salary: 225555.0
>>> class faculty:  #method1
...     def putdata(self):
...         self.id=int(input("enter faculty id : "))
...         self.name=input("enter name : ")
...
...         self.salary=float(input("Enter faculty salary : "))
...     def display(self):
...         print("Faculty  id:",self.id)
...         print("Faculty name:",self.name)
...         print("Faculty Salary:",self.salary)
... a=faculty()
... ##a.putdata()
... a.display()
...
Traceback (most recent call last):
  File "<python-input-3>", line 13, in <module>
    a.display()
    ~~~~~~~~~^^
  File "<python-input-3>", line 8, in display
    print("Faculty  id:",self.id)
                         ^^^^^^^
AttributeError: 'faculty' object has no attribute 'id'
>>> class faculty:  #method1
...     def __init__(self):
...         self.id=int(input("enter faculty id : "))
...         self.name=input("enter name : ")
...
...         self.salary=float(input("Enter faculty salary : "))
...     def display(self):
...         print("Faculty  id:",self.id)
...         print("Faculty name:",self.name)
...         print("Faculty Salary:",self.salary)
... a=faculty()
... ##a.putdata()
... a.display()
...
enter faculty id : 54
enter name : Shayam
Enter faculty salary : 5425
Faculty  id: 54
Faculty name: Shayam
Faculty Salary: 5425.0
>>> class faculty:  #method1
...     def __init__(self):
...         self.id=int(input("enter faculty id : "))
...         self.name=input("enter name : ")
...
...         self.salary=float(input("Enter faculty salary : "))
...     def display(self):
...         print("Faculty  id:",self.id)
...         print("Faculty name:",self.name)
...         print("Faculty Salary:",self.salary)
... a=faculty()
... b=faculty()
... a.display()
... b.display()
...
enter faculty id : 1
enter name : Raja
Enter faculty salary : 54820000
enter faculty id : 2
enter name : Rani
Enter faculty salary : 25454000
Faculty  id: 1
Faculty name: Raja
Faculty Salary: 54820000.0
Faculty  id: 2
Faculty name: Rani
Faculty Salary: 25454000.0
>>> class faculty:  #method1
...     def __init__(self,a,b,c):
...         self.f_id=a
...         self.name=b
...         self.salary=c
...     def display(self):
...         print("Faculty  id:",self.id)
...         print("Faculty name:",self.name)
...         print("Faculty Salary:",self.salary)
... a=faculty(1,"Satish",30000)
... a.display()
...
Traceback (most recent call last):
  File "<python-input-6>", line 11, in <module>
    a.display()
    ~~~~~~~~~^^
  File "<python-input-6>", line 7, in display
    print("Faculty  id:",self.id)
                         ^^^^^^^
AttributeError: 'faculty' object has no attribute 'id'
>>> class faculty:  #method1
...     def __init__(self,a,b,c):
...         self.f_id=a
...         self.name=b
...         self.salary=c
...     def display(self):
...         print("Faculty  id:",self.f_id)
...         print("Faculty name:",self.name)
...         print("Faculty Salary:",self.salary)
... a=faculty(1,"Satish",30000)
... a.display()
...
Faculty  id: 1
Faculty name: Satish
Faculty Salary: 30000


**Inheritance In Python**


>>> class OTTSubscription:
...     def __init__ (self, subscription_id ,plan,total_payment):
...         self.id=subscription_id
...         self.plan=plan
...         self.payment=total_payment
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
...
... netflix=OTTSubscription(121212,'monthly',1000)
... netflix.plan
... netflix.subscribe()
...
Subscriber with 121212 id subscribed to the monthly plan


>>> class OTTSubscription:
...     def __init__ (self, subscription_id ,plan,total_payment):
...         self.id=subscription_id
...         self.plan=plan
...         self.payment=total_payment
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
...
... netflix=OTTSubscription(121212,'monthly',1000)
... netflix.plan

...
'monthly'



>>> class OTTSubscription:
...     def __init__ (self, subscription_id ,plan,total_payment):
...         self.id=subscription_id
...         self.plan=plan
...         self.payment=total_payment
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
...
... netflix=OTTSubscription(121212,'monthly',1000)
... netflix.plan
... netflix.unsubscribe()
...
Subscriber with 121212 id Unsubscribed to the monthly plan

>>> class OTTSubscription:
...     def __init__ (self, subscription_id ,plan,total_payment):
...         self.id=subscription_id
...         self.plan=plan
...         self.payment=total_payment
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
...
... netflix=OTTSubscription(121212,'monthly',1000)
... netflix.plan
... netflix.subscribe()
... netflix.unsubscribe()
...
Subscriber with 121212 id subscribed to the monthly plan
Subscriber with 121212 id Unsubscribed to the monthly plan

>>> class OTTSubscription:
...     def __init__ (self, subscriptio_id ,plan,total_payment):
...         self.id=subscription_id
...         self.plan=plan
...         self.total_payment=total_payment
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
... class PremiumSubscription(OTTSubscription):
...     def __init__ (self,subscription_id,plan,total_payment,screens):
...         self.id=subscription_id
...         self.plan=plan
...         self.payment=total_payment
...         self.max_screens=screens
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
...     def set_max_screens(self,screens):
...         self.max_screens=screens
...         print(f"maximum screen set to {self.max_screens} in Premium plan")
...
... netflix = PremiumSubscription("123456","monthly",1,1200)
... netflix.subscribe()
... netflix.set_max_screens(4)
...
Subscriber with 123456 id subscribed to the monthly plan
maximum screen set to 4 in Premium plan

>>> class OTTSubscription:
...     def __init__ (self, subscription_id ,plan,total_payment):
...         self.id=subscription_id
...         self.plan=plan
...         self.total_payment=total_payment
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
... class PremiumSubscription(OTTSubscription):
...     def __init__ (self,subscription_id,plan,total_payment,screens):
...         self.id=subscription_id
...         self.plan=plan
...         self.payment=total_payment
...         self.max_screens=screens
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
...     def set_max_screens(self,screens):
...         self.max_screens=screens
...         print(f"maximum screen set to {self.max_screens} in Premium plan")
...
... myott=OTTSubscription("142536","quater",100)
... myott.plan
...
'quater'

>>> class OTTSubscription:
...     def __init__ (self, subscription_id ,plan,total_payment):
...         self.id=subscription_id
...         self.plan=plan
...         self.total_payment=total_payment
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
... class PremiumSubscription(OTTSubscription):
...     def __init__ (self,subscription_id,plan,total_payment,screens):
...         self.id=subscription_id
...         self.plan=plan
...         self.payment=total_payment
...         self.max_screens=screens
...     def subscribe(self):
...         print(f"Subscriber with {self.id} id subscribed to the {self.plan} plan")
...     def unsubscribe(self):
...         print(f"Subscriber with {self.id} id Unsubscribed to the {self.plan} plan")
...     def set_max_screens(self,screens):
...         self.max_screens=screens
...         print(f"maximum screen set to {self.max_screens} in Premium plan")
...
... myott=OTTSubscription("142536","quater",100) ## Parent Class
... myott.set_max_screens(2) ## Child Class Not Access
...
Traceback (most recent call last):
  File "<python-input-27>", line 26, in <module>
    myott.set_max_screens(2)
    ^^^^^^^^^^^^^^^^^^^^^
AttributeError: 'OTTSubscription' object has no attribute 'set_max_screens'
>>>



**Generators in Python | Yield Function in Python With Execution**
>>> def creater():
...     list=[]
...     i=1
...     while i<=200:
...         list.append(i)
...         i+=1
...     return list
...
>>> def creater():
...     list=[]
...     i=1
...     while i<=200:
...         list.append(i)
...         i+=1
...     return list
...
... print(creater())
...
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 196, 197, 198, 199, 200]
>>> numbers=list(range(1,201))
>>> print(numbers)
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 196, 197, 198, 199, 200]
>>> import sys
... def creater():
...     list=[]
...     i=1
...     while i<=200:
...         list.append(i)
...         i+=1
...     return list
...
... print(creater())
... z=sys.getsizeof(list)
... print("Size Of :",z)
...
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 196, 197, 198, 199, 200]
Size Of : 416
>>> import sys
... def creater():
...     list=[]
...     i=1
...     while i<=200:
...         list.append(i)
...         i+=1
...     return list
...
... print(creater())
... z=sys.getsizeof(list)
... print("Size Of :",z)
... print([num+10 for num in creater()])
...
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 196, 197, 198, 199, 200]
Size Of : 416
[11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 196, 197, 198, 199, 200, 201, 202, 203, 204, 205, 206, 207, 208, 209, 210]
>>> import sys
... def creater1():
...     list=[]
...     i=1
...     while i<=200:
...         yield i
...         i+=1
...     return list
... print(creater1())
... x=creater1()
... print(next(x))
...
<generator object creater1 at 0x000001769E500D40>
1
>>> import sys
... def creater1():
...     list=[]
...     i=1
...     while i<=200:
...         yield i
...         i+=1
...     return list
... print(creater1())
... x=creater1()
... print(next(x))
...
<generator object creater1 at 0x000001769F033100>
1
>>> import sys
... def creater1():
...     list=[]
...     i=1
...     while i<=200:
...         yield i
...         i+=1
...     return list
... print(creater1())
... x=creater1()
... print(next(x))
... print(next(x))
... print(next(x))
... print(next(x))
... print(next(x))
...
<generator object creater1 at 0x000001769F0C01E0>
1
2
3
4
5
>>> import sys
... def creater1():
...     list=[]
...     i=1
...     while i<=200:
...         yield i
...         i+=1
...     return list
... print(creater1())
... x=creater1()
... print(next(x))
... print(next(x))
... print(next(x))
... print(next(x))
... print(next(x))
... print(list(x))
...
<generator object creater1 at 0x000001769F0C05F0>
1
2
3
4
5
[6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 196, 197, 198, 199, 200]

**Append(), Extend() , Add() , Update() in Python With Excution**


>>> x=[1,2,3]
>>> print(x)
[1, 2, 3]
>>> x.append(100)
>>> print(x)
[1, 2, 3, 100]
>>> x.append(100,200)
Traceback (most recent call last):
  File "<python-input-17>", line 1, in <module>
    x.append(100,200)
    ~~~~~~~~^^^^^^^^
TypeError: list.append() takes exactly one argument (2 given)
>>> x.append([100,200])
>>> print(x)
[1, 2, 3, [100, 200]]
>>> x.extend([100,200])
>>> print(x)
[1, 2, 3, [100, 200], 100, 200]
>>> y=[1,2,3]
>>>
>>> y.extend([100,200])
>>> print(x)
[1, 2, 3, [100, 200], 100, 200]
>>> print(y)
[1, 2, 3, 100, 200]
>>>
>>>
>>> set1={10,20,30}
>>> ##Adding a single element
>>> set1.add(40)
>>> print(set1)
{40, 10, 20, 30}
>>> set1={10,20,30}
>>> set1.add(40)
>>> ##Double Value Not Considerd
>>> print(set1)
{40, 10, 20, 30}
>>> set1.update({50,60})
>>> print(set1)
{50, 20, 40, 10, 60, 30}

**Map() & Filter() in Python With Execution**


>>> def grade(marks):
...     if marks >=90:
...         return 'A'
...     elif 80 <= marks <90:
...         return 'B'
...     elif 70 <= marks <80:
...         return 'C'
...     elif 60 <= marks <70:
...         return 'D'
...     else:
...         return 'F'
... grades = map(grade ,marks)
... print("Grades:",next(grades))
... print("Grades:",next(grades))
... print("Grades:",next(grades))
... print("Grades:",next(grades))
...
Grades: C
Grades: A
Grades: D
Grades: B
>>> def grade(marks):
...     if marks >=90:
...         return 'A'
...     elif 80 <= marks <90:
...         return 'B'
...     elif 70 <= marks <80:
...         return 'C'
...     elif 60 <= marks <70:
...         return 'D'
...     else:
...         return 'F'
... grades = map(grade ,marks)
... print("Grades:",list(grades))
...
Grades: ['C', 'A', 'D', 'B', 'F']
>>> def grade(marks):
...     if marks >=90:
...         return 'A'
...     elif 80 <= marks <90:
...         return 'B'
...     elif 70 <= marks <80:
...         return 'C'
...     elif 60 <= marks <70:
...         return 'D'
...     else:
...         return 'F'
... grades = map(grade ,marks)
... print("Exam Scores:",marks)
... print("Grades:",list(grades))
...
Exam Scores: [77, 97, 64, 85, 55]
Grades: ['C', 'A', 'D', 'B', 'F']

>>> def grade(marks):
...     if marks >=90:
...         return 'A'
...     elif 80 <= marks <90:
...         return 'B'
...     elif 70 <= marks <80:
...         return 'C'
...     elif 60 <= marks <70:
...         return 'D'
...     else:
...         return 'F'
... grades = list(map(grade ,marks))
... print("Exam Scores:",marks)
... print("Grades:",(grades))
...
Exam Scores: [77, 97, 64, 85, 55]
Grades: ['C', 'A', 'D', 'B', 'F']


>>> marks = [77,97,64,85,55]
>>> def failing(score):
...     return score < 60
... result = filter(failing, marks)
... print("Failing scores:",list(result))
...
Failing scores: [55]
>>> marks = [77,97,64,85,55,30,59,60]
>>> def failing(score):
...     return score < 60
... result = filter(failing, marks)
... print("Failing scores:",list(result))
...
Failing scores: [55, 30, 59]



**Lambda () Function**

 def even(x):
...     return x%2 == 0
... evens = list(filter(even,numbers))
... print("Even Numbers:",evens)
...
Even Numbers: [20, 40, 60, 80, 100]
>>> def even(x):
...     return x%2 == 0
... evens = list(filter(lambda x: x%2 == 0 and x>50 ,numbers))
... print("Even Numbers:",evens)
...
Even Numbers: [60, 80, 100]


>>> numbers = [11,20,31,40,51,60,71,80,91,100]
>>> evens = list(filter(lambda x: x%2 == 0 and x>50 ,numbers))
... print("Even Numbers:",evens)
...
Even Numbers: [60, 80, 100]


>>> evens = list(filter(lambda x: x%2 == 0 and x>0 ,numbers))
... print("Even Numbers:",evens)
...
Even Numbers: [20, 40, 60, 80, 100]


>>> evens = list(filter(lambda x: x%2 == 0 and x>0 ,numbers))
... print("Even Numbers:",evens)
...
Even Numbers: [20, 40, 60, 80, 100]
>>>
>>>
>>> city =['jaipur','kota','chandigarh','delhi','Muzaffarpur']
>>> def length(city):
...     return len(city)
... sort = sorted(city,key=length)
... print('Sorted words by length:',sort)
...
Sorted words by length: ['kota', 'delhi', 'jaipur', 'chandigarh', 'Muzaffarpur']
>>> city =['jaipur','kota','chandigarh','delhi','Muzaffarpur']
>>> sort = sorted(city,key=lambda x: ;len(x))print('Sorted words by length:',sort)
  File "<python-input-78>", line 1
    sort = sorted(city,key=lambda x: ;len(x))print('Sorted words by length:',sort)
                                     ^
SyntaxError: invalid syntax
>>> city =['jaipur','kota','chandigarh','delhi','Muzaffarpur']
>>> sort = sorted(city,key=lambda x: ;len(x))print('Sorted words by length:',sort)
  File "<python-input-80>", line 1
    sort = sorted(city,key=lambda x: ;len(x))print('Sorted words by length:',sort)
                                     ^
SyntaxError: invalid syntax
>>> city =['jaipur','kota','chandigarh','delhi','Muzaffarpur']
>>>
... sort = sorted(city,key=lambda x: ;len(x))
... print('Sorted words by length:',sort)
...
  File "<python-input-82>", line 2
    sort = sorted(city,key=lambda x: ;len(x))
                                     ^
SyntaxError: invalid syntax
>>> city =['jaipur','kota','chandigarh','delhi','Muzaffarpur']
>>>
... sort = sorted(city,key=lambda x: len(x))
... print('Sorted words by length:',sort)
...
Sorted words by length: ['kota', 'delhi', 'jaipur', 'chandigarh', 'Muzaffarpur']
>>> sort = sorted(city,key=lambda x: len(x),reverse=true)
... print('Sorted words by length:',sort)
...
Traceback (most recent call last):
  File "<python-input-85>", line 1, in <module>
    sort = sorted(city,key=lambda x: len(x),reverse=true)
                                                    ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?
>>> sort = sorted(city,key=lambda x: len(x),reverse=True)
... print('Sorted words by length:',sort)
...
Sorted words by length: ['Muzaffarpur', 'chandigarh', 'jaipur', 'delhi', 'kota']



**Queue In Python**

>>> class queue:
...     def __init__(self):
...         self.values=[]
...     def enqueue(self,x):
...         self.values.append(x)
...     def dequeue(self):
...         front=self.values[0]
...         self.values = self.values[1:]
...         return front
... q1=queue()
... q1.enqueue(10)
... q1.enqueue(20)
... q1.enqueue(30)
... q1.enqueue(40)
... print(q1.values)
... print("Element Enqueue:")
... q1.enqueue(50)
... print(q1.values)
... print("First Element Dequeue:",q1.dequeue())
... print('Second Element Dequeue:',q1.dequeue())
... print(q1.values)
...
[10, 20, 30, 40]
Element Enqueue:
[10, 20, 30, 40, 50]
First Element Dequeue: 10
Second Element Dequeue: 20
[30, 40, 50]

**Stack IN Python**

>>> class stack:
...     def __init__(self):
...         self.values=[]
...     def push(self,x):
...         self.values=[x]+self.values
...     def pop(self):
...         return self.values.pop(0)
... s=stack()
... s.push(10)
... s.push(20)
... s.push(30)
... s.push(40)
... print("Push The Element One by One -:- ")
... print(s.values)
... s.pop()
... s.pop()
... print("Pop The Element One by One -:- ")
... print(s.values)
...
Push The Element One by One -:-
[40, 30, 20, 10]
Pop The Element One by One -:-
[20, 10]


**Decorator in Python**
**Decorator is a function that takes another function as argument and returns a function.**

>>> def decorator(func):
...     def wrapper():
...         print('Transaction initiated')
...         func()
...         print('Transaction Completed')
...     return wrapper
... def hello():
...     print('....Executing all steps of Transaction....')
... hello1=decorator(hello)
... hello1()
...
Transaction initiated
....Executing all steps of Transaction....
Transaction Completed


>>> def decorator(func):
...     def wrapper():
...         print('Transaction initiated')
...         func()
...         print('Transaction Completed')
...     return wrapper
... @decorator
... def hello():
...     print('....Executing all steps of Transaction....')
... hello()
...
Transaction initiated
....Executing all steps of Transaction....
Transaction Completed


**List & Dictionary Comprehension in Python**

>>> list= []
>>> for i in range(15):
...     if i%2==0:
...         list.append(i)
... print(list)
...
[0, 2, 4, 6, 8, 10, 12, 14]


>>> list1=[i for i in range(15) if i%2==0]
>>> print(list1)
[0, 2, 4, 6, 8, 10, 12, 14]
>>>
>>> 
>>> list1=[i*i for i in range(15) if i%2==0]
>>> print(list1)
[0, 4, 16, 36, 64, 100, 144, 196]
>>>
>>> **{expression for item in iterable if condition}**
>>>
>>> 
>>> list1=[i**2 for i in range(15) if i%2==0]
>>> print(list1)
[0, 4, 16, 36, 64, 100, 144, 196]
>>>
>>>
>>>
>>> dict={}
>>> for i in range(10):
...     if i%2==0:
...         dict[i]=i*i
... print(dict)
...
{0: 0, 2: 4, 4: 16, 6: 36, 8: 64}
>>> 
>>> **{Key : valuue for item initerable if condition}**
>>> 
>>> dict1={i:i*i for i in range(10) if i%2==0}
>>> print(dict1)
{0: 0, 2: 4, 4: 16, 6: 36, 8: 64}


**Execution Time of Python**

>>> import statistics
>>> import time
>>> start_time = time.time()
>>>
>>>
>>> data =[200000,5000,600000,4545789,200000,343421,50000]
>>>
>>> mean_value=statistics.mean(data)
>>> median_value=statistics.median(data)
>>> mode_value=statistics.mode(data)
>>>
>>> print(f"Mean: {mean_value}")
Mean: 849172.8571428572
>>> print(f"Median: {median_value}")
Median: 200000
>>> print(f"Mode: {mode_value}")
Mode: 200000
>>> end_time=time.time()
>>> total_time=end_time-start_time
>>> print(f"Total time taken:{total_time} seconds")
Total time taken:379.7839069366455 seconds


**Python code for Mean,Median,Mode,SD,Variance and Range**


>>> import statistics as stat
>>> data=[2,3,4,5,8,9,32]

>>> meanval=stat.mean(data)
 >>> print("Mean Value:",meanval)
Mean Value: 9

>>> med_val=stat.median(data)
>>> print("Median Value:",med_val)
Median Value: 5

>>> mod_val=stat.mode(data)
>>> print("Mode Value:",mod_val)
Mode Value: 2


>>> var_val=stat.variance(data)
>>> print("Varinance Value:",var_val)
Varinance Value: 109.33333333333333

>>> sd_val=stat.stdev(data)
>>> print(" Sd_Value:",sd_val)
 Sd_Value: 10.456258094238748


**Nanespace in Python**

**It is a container that hold a set of identifiersn (such as variable names, function names, class names ) and their corresponding objects (such as values,function ,instances of classes).**

**Types**
**Local Namespace(within a function)**
**Global Namespace(top level of a module or script)**
**Built-in Namespace(built-in function ,types and exceptions)**
**Module Namespace (function within Module)**
**class Namespace(contains attributes and methods)**

>>> global_var=100
>>> def my_function():
...     local_var=200
...     print(local_var,global_var)
... my_function()
...
200 100
>>> def my_function():
...     local_var=200
...     print(global_var,local_var)
... my_function()
...
100 200





**Module In Python**

**a module is a file containing Python definitions and statements.**
**Provide Proper Organization**
**Code reusability**
**Namespace Management**
**Encapsulation**



>>> def add(x, y):
...     return x+y
... def subtract(x ,y):
...     return x-y
... def multiply(x,y):
...     return x*y
... def divide(x ,y):
...     if y!=0:
...         return x/y
...     else:
...         return "Cannot divide by zero"

import calculator

print("Addition of 5 and 4 is :",calculator.add(5,4))
print("Subtraction of 7 and 2 is :",calculator.subtract(7,2))
print("Multiplication of 3 and 4 is :",calculator.multiply(3,4))
print("Division of 12 and 10 is :",calculator.divide(12,10))

**Not Excution**

