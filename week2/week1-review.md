
## Review of Week 1

### What are the 3 Pillars of OOP?

The 3 characteristics ("*pillars*") that make OOP so useful are:

- Encapsulation
- Polymorphism
- Inheritance

Some people say "Abstraction" is a 4th pillar.

OOP provides a very good *abstraction* since encapsulation enables us to define software objects that closely resemble things in the real world (having properties, knowledge, and behavior). And polymorphism lets us use different types interchangeably.

In fact, though, *abstraction* is everywhere in computer programming -- not just OOP.  When you write:
```python
x = sqrt(2)
```
that one statement contains many abstractions! 

- `x` is an abstraction for a memory location containing a value
- `=` is an abstraction for storing a value in a memory location
- `sqrt()` is an abstraction for performing an algorithm to approximate the square root of a number
- `2` is an abstraction for a bit pattern representing the int value 2

### Python Usage

* How to get today's date and the year?
  ```python
  import datetime
  today = datetime.date.today()
  year = today.year
  ```

* How to write a function that accepts a variable number of parameters?
  - use `*args` as parameter. You can use **any** parameter name instead of "args". Only the asterisk (`*`) is important.
    ```python
    def printall(*args):
        """ args contains a tuple of the arguments"""
        for x in args:
            print(x)

    >>> printall("hi")
    hi
    >>> from datetime import date
    >>> printall("today" "is", date.today())
    today
    is
    2024-01-16
    ```
   - for a **method** with variable number of arguments, write the "self" parameter before the var-args:
     ```python
     def methodname(self, *args)
     ```

* How to create a shallow copy of a list?
  ```python
  import copy
  list1 = [1,2,3]
  list2 = copy.copy(list1)
  list2.pop()
  3
  list2
  [1, 2]
  # but the original list does not change
  list1
  [1, 2, 3]
  ```

* What is a *shallow copy*?    
  For a list (or other collection), a **shallow** copy copies the list but does not make a copy of each element in the list.  Instead, elements in the copy *refer to* the same objects as the original list.

* Is a shallow copy a problem for `Wallet.get_items()`?  
   No - because Money and its subclasses are *immutable*. So, it is safe for `wallet.items` and the copy returned by `get_items()` to refer to the same money objects.

