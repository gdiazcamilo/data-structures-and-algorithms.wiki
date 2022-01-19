Algorithm efficiency is measured in a mathematical notation called Big O.

It looks something like "_O(mathematical expression)_", examples:
* O(n)
* O(n<sup>2</sup>)
* O(nm)

We can measure time efficiency and space efficiency. The most common is time efficiency.
Time and space (memory) are often competing. Most of the time you need to sacrifice space (use more memory) to save time (process faster) or take a longer processing time to save space.

The letter `n` is usually used to represent the size of the input of a function.
Examples:

O(1)
```python
    def func():
        print('this a function')
```

O(2)
```python    
def func():
    print('this a function')
    print('this is a function x2')
``` 

O(n)
```python
    def func(nums):
        for n in nums:
            print(n)
```

O(n<sup>2</sup>)
```python
    def func(nums):
        for n in nums:
            for x in n:
                 print(f'n==x -> {n==x}')
```

An algorithm also has a best case, average case, and worst-case scenario. For example:

```python
    def func(nums):
        for n in nums:
            if len(n) < 10:
                for x in n:
                    print(f'n==x -> {n==x}')
            else:
                print(n)
```
The worst-case for the function above is O(n<sup>2</sup>). But if the input does not include numbers higher than 100, the best-case scenario will be executed: O(n)