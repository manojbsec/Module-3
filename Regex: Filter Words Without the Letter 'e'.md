# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
num = int(input("Enter a number: "))

temp = num

rev = 0


while temp > 0:
    rev = (10 * rev) + (temp % 10)

    temp = temp // 10


if rev == num:

    print(f"{num} is a palindrome.")

else:

    print(f"{num} is not a palindrome.")
## Output
Enter a number: 121

121 is a palindrome.
## Result
Thus, the Python program to check whether a given number is a palindrome by reversing its digits using a while loop was written and executed successfully.
