## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```python
dict1 = {1: 10, 2: 20}
dict2 = {3: 30, 4: 40}

def merge():
    return {**dict1, **dict2}

print(merge())
```


## Output
<img width="1242" height="312" alt="image" src="https://github.com/user-attachments/assets/130b4827-df0e-47a0-af32-4711d13b0cf1" />
## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was successfully implemented.
