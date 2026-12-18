# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```python
def line_count():
    file = open("story.txt", "r")
    count = 0
    for line in file:
        if line[0] != 'T':
            count += 1
    file.close()
    print("No of lines not starting with 'T'=", count)

line_count()
```

## Output
```text
No of lines not starting with 'T'= 3
```
*(Note: Assuming `story.txt` contains 3 lines that do not begin with `'T'`)*

## Result
Thus, the Python program that reads `story.txt` and counts the number of lines not starting with the character `'T'` has been executed successfully, and the output was verified.
