                                                 ## PYTHON LAB-1 ## 
NAME : SINDHUJA THOUTULA 
CLASS ID : 48


OBJECTIVE :
 
The primary motive of the given Assignment is to implement simple programs in Python language such as the password validation, finding the middle,longest and reversing the words in a statement, finding the triplets from the given set of numbers that equals to zero and finding the mutual and the left over students from the given two lists. 


FEATURES : 

Few main features of this assignment is to implement python programming using the tuples, loops, lists, functions etc.


PYTHON CONFIGURATION : 

PyCharm version 3.6


INPUT/OUTPUT SCREENSHOTS :

1) ![](https://github.com/SindhujaThoutula/PYTHON-LAB-1/blob/master/Python%201.PNG)
![](https://github.com/SindhujaThoutula/PYTHON-LAB-1/blob/master/Python%201.2.PNG)

2) ![](https://github.com/SindhujaThoutula/PYTHON-LAB-1/blob/master/Python%202.PNG)

3) ![](https://github.com/SindhujaThoutula/PYTHON-LAB-1/blob/master/Python%203.PNG)

4) ![](https://github.com/SindhujaThoutula/PYTHON-LAB-1/blob/master/Python%204.PNG)


1) CODE SNIPPET : While loops are here used to hence represent the password from the given requirements through Python language

SpecialSym=['$','@','!','*']
while True:
    password= input("Hit a password :")
    if len(password)< 6:
        print("The password length should be in between 6-16 characters")
        continue
    elif len(password)> 16 :
        print("The password length should be not be > 16")
        continue
    elif not any(char.isdigit() for char in password):
        print('The password should contain atleast one number')
        continue
    elif not any(char.isupper() for char in password):
        print('The password should contain atleast one uppercase letter')
        continue
    elif not any(char.islower() for char in password):
        print('The password should contain atleast one lowercase letter')
        continue
    elif not any(char in SpecialSym for char in password):
        print('The password should contain atleast 1 of the following symbols $@#!')
        continue
    else :
        print("Password that you have entered is correct")
        print(password)
        break

2) CODE SNIPPET : Here using the lists, we tried to implement the middle word, the largest word and the reverse sequence of the words using var%2, sortedwords, [::-1].

sentence=input("State the sentence: ")
list1=sentence.split()
var1=len(list1)
if(var1%2==0):
    m=var1/2
    n=int(m-1)
    print(list1[n]+" "+list1[n+1])
else:
    m=int(var1/2)
    print(list1[m])
sortedwords=sorted(list1, key=len)
print(sortedwords[-1])
list2=''
list3=''
var2=len(list1)
n=0
for m in range(var2):
    list2=list1[n][::-1]
    print(list2)
    n=n+1

3)CODE SNIPPET : We used the lists here too to implement Python language to find out the common elements from two different lists and also to find out the uncommon elements from two different lists. These are also found using same_list.append, diff_list.append etc.

P1=['Saketh','Surya','Sindhu','Pavan','Ankitha','Bachina','Akash']
W1=['Anjan','Aditi','Pavan','Ankitha','Rohith','Valli']
var1=len(W1)
var2=len(P1)
a=0
same_list=[]
diff_list=[]
for i in range(var1):
    if W1[a] in P1:
        same_list.append(W1[a])
    else:
        diff_list.append(W1[a])
    a=a+1
b=0
for j in range(var2):
         if P1[b] not in W1:
          diff_list.append(P1[b])
          b=b+1
print(same_list)
print(diff_list)


4)CODE SNIPPET : The triplets from the following given numbers are found such that their sum equals to zero using Python language by the usage of basic for loops and if, while statements and printing the results.

x = [-1, 0, 3, 2, 1, -3, -4]
result = []
x.sort()
a=len(x)-1
for i in range(len(x)-2):
    l = i + 1
    while (l < a):
        sum_ = x[i] + x[l] + x[a]
        if (sum_ < 0):
            l = l + 1
        if (sum_ > 0):
            a = a - 1
        if not sum_:
            result.append([x[i],x[l],x[a]])
            l = l + 1
print(result)


DEPLOYMENT EXPLANATION :

Code is written, run in Python language using PyCharm.


LIMITATIONS : 

No particular limitations. 

REFERENCES :

https://stackoverflow.com/questions/32833575/how-to-find-the-longest-word-in-python
https://www.geeksforgeeks.org/python-reverse-word-sentence
https://docs.python.org/2/library/sets.html
https://stackoverflow.com/questions/41524919/3sum-finding-all-unique-triplets-in-a-list-that-equal-0
https://w3schools.com









