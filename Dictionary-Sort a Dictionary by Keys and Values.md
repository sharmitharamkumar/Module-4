# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```python
dictionary = {'c': 'Apple', 'a': 'Mango', 'b': 'Banana'}

print("Original Dictionary:", dictionary)
print("Sorted by Keys:", dict(sorted(dictionary.items())))
print("Sorted by Values:", dict(sorted(dictionary.items(), key=lambda item: item[1])))
```


##  Output
<img width="1137" height="315" alt="image" src="https://github.com/user-attachments/assets/80813871-9bd1-4839-ac36-1d0a90862c55" />
## Result
Thus, the Python program to sort a dictionary alphabetically by its keys and values using the sorted() function and lambda expression was successfully executed.
