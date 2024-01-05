
## How To

* How to get today's date and the year?
  ```python
  import datetime
  today = datetime.date.today()
  year = today.year
  ```

* How to write a function with a variable number of parameters?
  - use `*args` as parameter. You can use **any** parameter name instead of "args". Only the `*` is important.
    ```python
    def printall(*args):
        """ args contains a tuple of the arguments"""
        for x in args:
            print(x)

    >>> printall("hi")
    hi
    >>> printall("many", "args", 22, "!")
    many
    args
    22
    !
    ```
   - for a **method** with variable number of arguments, write the "self" parameter before the var-args:
     ```python
     def methodname(self, *args)
     ```

* How to create a shallow copy of a list?
  ```python
  import copy
  lst = [1,2,3]
  list2 = copy.copy(lst)
  list2.pop()
  3
  list2
  [1, 2]
  # but the original list does not change
  lst
  [1, 2, 3]
  ```

* What's a shallow copy?    
  For a list, a **shallow** copy copies the list but does not make a copy of each element in the list.  Instead it just *references* the same objects as the original list.    
  Is this a problem?  No - because Money and Cash are *immutable*. So two lists (wallet.items and the returned list) can refer to the same Cash object, but code cannot change the Cash object.
