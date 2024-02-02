## Week 4 Homework: Length Converter with Console UI

Write a length converter that converts between different length units.

Write a console UI that prompts the user for "from" and "to" values, 
like this:
```
Type "help" for list of units, "quit" to quit.
Please input a quantity and unit.

Convert from: 4 meter
Convert to:   foot
4 meter = 13.12236 foot

Convert from: help

Available units:
millimeter, mm
centimeter, cm
meter, m
kilometer, km
foot, ft
inch, in
mile, mi
wa

Convert from: 5 wa
Convert to:   km
5 wa = 0.0100 kilometer
```

### Input/output Requirements

- ignore case of letters in unit names
- accept full unit name or standard abbreviation (km or kilometer for kilometer)
- output values should include reasonable precision but be readable (not 0.00000123123123123).  For very large and very small values use scientific notation. See hint below.

### Converter Requirements

- include at least 5 metric units, 2 Thai units, and 2 other units

### Design & Implementation Requirements

1. Use separate classes for:
   - user interface (`ConverterUI`)
   - converter logic and handling commands from the UI code (`Converter` class)
   - units information (`LengthUnit`)

2. Create a small "main" named `converter_app.py` that
   - creates instances of the classes and "wires" them together (set *dependencies*)
   - invokes the converter UI

3. Create a UML class diagram of your code design. Embed the UML as an image in the repository README.md file.


### Assignment URL and What to Submit

Clone this Github Classroom Assignment and add your files:

<https://github.com/jbrucker/programming2/wiki/hw4>

Your project should have at least these files:
```
converter.py
converter_app.py
converter_cui.py   "cui" means "console UI"
README.md          embed a UML class diagram in README
*.png              image of your UML class diagram
```

### Programming Hints

1. Consider this:
   ```python
   x = 1.2345678
   print(f"{x:.5g}")
   1.2346
   x = 0.000012345678
   print(f"{x:.5g}")
   1.2346e-05
   print(f"{x:.5G}")
   1.2346E-05
   x = 1234567890
   print(f"{x:.5g}")
   1.2346e+0.9
   ```
   Please don't be a *script kiddy* (someone who uses code without understanding). Experiment, read the docs, and choose the output format intelligently.

2. Enum is a class with a fixed set of instances defined in the Enum class:    
   https://docs.python.org/3.11/howto/enum.html
   ```python
   from enum import Enum

   class Weight(Enum):
       kilogram = 1.0
       gram = 0.001
       pound = 0.4535924
       ounce = 0.02834952 
       carat = 0.0002

   # enum members have a name and value attribute
   print(f"A {Weight.carat.name} has weight {Weight.carat.value} kg")
   'A carat has weight 0.0002 kg'

   # Weight has an inherited __getitem__ method, so you can use it as dict
   name = "pound"
   w = Weight[name]
   print(f"A {w.name} weighs {w.value} kg")
   'A pound weighs 0.4535924 kg'

   # Enum is iterable
   for unit in Weight:
       print(unit, unit.value)
   ```
   Enums can have methods just like any class, so you can add behavior or override inherited behavior.

3. Include an image file (somefile.png) in a Markdown file:
   ```markdown
   ![uml class diagram](./somefile.png)
   ```
   The text in `[...]` is displayed if the image cannot be shown. It is also used as assessability content (e.g. for blind people). So use descriptive text.
