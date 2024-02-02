## Design Patterns in This Course

For each design pattern, you should know:

- the situation it applies to 
- the *forces* or *intent* of the design problem
- how the pattern solves the design problem (the forces or intent)
- names of the parts of the design pattern
- UML class diagram of the structure for the Pattern. Be able to draw this from memory.
- how to implement it in Python, for a real application
- be able to write a one or two sentence description of the purpose
of the pattern and what it does.  For example:

> An *Iterator* enables us to write code that accesses each item in 
> a collection or data source without knowing the underlying structure 
> or API of the collection or data source.  
>
> All *iterators* behave the same regardless of the source of the items,
> which promotes code reuse and enables us to change the source of the iterator.

## Patterns You Should Know

- Adapter
- Command
- Decorator
- Factory Method
- Iterator
- Model View Controller (MVC)
- Observer
- Singleton
- State
- Strategy

The standard description of design patterns use *classes* and *objects*.
In a Python implementation, some objects can be replaced by *functions*;
for example, strategies in the *Strategy Pattern* can be functions.

You should be able to apply such patterns using both classes/objects
and as functions.

## Required Reading

[Design Patterns](https://refactoring.guru/design-patterns)
and [Design Patterns in Python](https://refactoring.guru/design-patterns/python) on Refactoring Guru.
- anything related to the required patterns on Refactoring Guru may be on a quiz or exam

## Other Good Sources

Please post any good design patterns pages on the class Discord, so everyone can benefit.

## Book

*Head First Design Patterns, 2nd Ed.* very memorable introduction, but *long*.
Read [Chapter 1 online][HFDP-ch1] to see what its like.

[HFDP-ch1]: https://www.oreilly.com/library/view/head-first-design/9781492077992/ch01.html
