# Tasks

## Task 1:
In this task my code: 
- Take user input and save them into the variables named num1 and num2.
- The two blank print() functions seperate the output and input prompt.
- For addition I did num1 + num2 (Used plus opreator '+') and saved it in add variable.
- For subtraction I did num1 - num2 (Used minus opreator '-') and saved it in sub variable.
- For multiplication I did num1 * num2 (Used asterisk opreator '*') and saved it in mul variable.
- For division I did num1 / num2 (Used forward slash opreator '/') and saved it in div variable.
- I added 4 print statements and printed all four results corresponding to the operation name.

```python
'''User inputs the number'''
num1 = int(input("Enter the first number: "))
num2 = int(input("Enter the second number: "))

'''Empty prints for leaving the space'''
print("")
print("")

'''Operations logic'''
add = num1+num2
sub = num1-num2
mul = num1*num2
div = num1/num2

'''Print Statments'''
print("Addition:", add)
print("Subraction:", sub)
print("Multiplication:", mul)
print("Division:", div)
```

Output:
```
Enter the first number: 5
Enter the second number: 10


Addition: 15
Subraction: -5
Multiplication: 50
Division: 0.5
```

## Task 2:
- Take user input and save them in variables named first_name and last_name.
- Write a print() function to print the presonalized greeting with the user first and the last name.

```python
'''User inputs'''
first_name = input("Enter your first name: ") 
last_name = input("Enter your last name: ")

'''Print function to print a personalized greeting message'''
print("Hello", first_name, last_name, "nice to meet you.")
```

Output:
```
Enter your first name: Amit 
Enter your last name: Singh
Hello Amit Singh nice to meet you.
```
