##      Objective: Use role-based prompts for personalized feedback.
###     Ask the model to act as a coding mentor.
###     Provide a simple piece of code (e.g., a Python function with a bug).
###     Prompt the model: "Act as a mentor reviewing this code. Provide corrections and explain improvements."
####    Prompt
-   given the concatenation below, act as a mentor reviewing this code.
```python
first_name = ("Ayande")
last_name = (David)
full_Name = first_name + last_name
print()full_Name
```
####    Results
#####   Problem 1 — Missing quotes
```python
    last_name = (David)
```
-   Python interprets David as a variable, not a string.
-   Since no variable named David exists → NameError.
#####   Correction
Must be: 
```python
last_name = "David"
```
#####   Problem 2 — Parentheses not needed
```python
first_name = ("Ayande")
```
-   Parentheses are unnecessary for simple assignment.
-   Not wrong, but stylistically noisy.
#####   Correction
Preferable: 
```python
first_name = "Ayande"
```
#####   Problem 3 — Variable naming inconsistency
```python
full_Name
```
-   Python convention → snake_case
-   Mixed case reduces readability.
#####   Correction
Preferable: 
```python
full_name
```
#####   Problem 4 — Incorrect print syntax
```python
print()full_Name
```
-   print() is called with nothing.
-   Then full_Name is written separately → syntax error.
#####  Correction
Must be: 
```python
print(full_name)
```
#####   Problem 5 — Missing space between names
```python
full_name = first_name + last_name
```
-   Output → AyandeDavid
-   Usually we want a space.
#####  Correction
should be:
```python
full_name = first_name + " " + last_name
```
####    Correct version
```python
first_name = "Ayande"
last_name = "David"
full_name = first_name + " " + last_name
print(full_name)
```
####    Improvements
- Having seen the right way to write a  python code with regards to both the syntax and the variables, I have now understood the best way to write a python code without errors and with even more improves formats given the insight i have gotten from the prompt. With this explanation I can now write the same code this way:
```python
first_name = "Ayande"
last_name = "David"
full_name = f"{first_name} {last_name}"
print(full_name)
```
###     Review the response and check if the role influences feedback style.
- Of course, the role influences feedback in the sense that, AI didn't just give me the correct version of my code it actually explained everything in details, giving me an even more advanced way of writing the same code. This shows mentorship and tutorship, I don't just get an answer but get an improved way of doing my task.