## Coding conventions

**Contents**
* [Packages and Modules](#packages-and-modules)
* [Classes](#classes)
* [Methods](#methods)
* [Docstrings](#docstrings)
  * [Module-level Docstrings](#module-level-docstrings)
  * [Class-level Docstrings](#class-level-docstrings)
  * [Method and Function-level Docstrings](#method-and-function-level-docstrings)
* [Basic Programming Conventions](#basic-programming-conventions)

The conventions we discuss here mostly align with [PEP 0008](https://www.python.org/dev/peps/pep-0008/), the standard style guide for Python code, and [PEP 0287](https://www.python.org/dev/peps/pep-0287/) - the reStructureText Docstring format. Since those documents are quite verbose, we'll cover a more project-specific convention and only tell you exactly what you need to know to get started developing new STANDFIRE tools.

#### Packages and Modules

Both package and modules names are all lowercase.  Use an underscore only if it improves readability. Subpackage names should follow the same convention.

```
standfire                   : package
|--fuels.py                 : module
|--utils                    : subpackage 
    |--unit_converter.py    : module
```

#### Classes

Class name use the CamelCase convention.  The first letter in the class name should alway be capitalized. If the class name includes to words then also capitalize the first letter of the second word, but don't use an underscore to join the words.

```python
         [package] [module]          [class]
>>> from standfire.intervene import CrownSpace
```

#### Methods

Use the same convention as packages and modules for method names.

```python
def get_crown_vol(tree, geom="frustum"):
    if geom == "frustum":
        return (PI * tree['crlth']) / 3 * (tree['crd'] + tree['crd'] * 1 + pow(1, 2))
    if geom == "cone":
        return PI * pow(tree['cradius'], 2) * (tree['crlth'] / 3)
```


#### Variables

Be descriptive when naming variable. Refrain from using names like ``p`` or ``vT`` unless they are variable in an equation described in the docstring.  Again, just like our naming conventions for packages, modules, and methods, use all lowercase and an underscore to join words.

```python
>>> p = 12.3
```
Bad: only use single letter variable names if it can be interpreted by someone reading your code. ``x = 12.3`` is acceptable if you're describing the x position in a coordinate system

```python
>>> crown_vol = 5.6
```
Good: ``crown_volume = 5.6`` is also acceptable. ``cv = 5.6`` would be confusing. Be descriptive.

#### Comments

We like comments **above** the line or block of code, not to the right of the statement.

Like this...

```python
# get the last x coordinate in the list
last_x = x[-1]
```

Not like this...

```python
last_x = x[-1] # get the last x coordinate in the list
```

Remember to leave a space between the hash tag and the text of the comment. Python won't complain, but readability ``==`` maintainability. Also, comments need not to be placed above every line of code. Clearly written code will speak for itself. Reserve comments for situations where you think another developer might be confused about what the code is actually doing.

#### Docstrings

Docstrings are arguably the most important convention to follow since they speak to both developers and users. The entire STANDFIRE API Reference is assembled by collecting module, class, and method docstrings.  We use reStructuredText for all docstrings and Sphinx to gather them and build the documentation. As this process is automated it's important to pay close attention to the following conventions.

##### Module-level Docstrings

Module level docstrings are quite simple. At the top of each module write a description of what the module does. This description can be short or long, just so it summarizes the purpose of the module and its basic usage of the enclosed classes. After the description denote the authors who wrote the module and the date. If the IDE you are using automatically generates a header for the file, then replace it with a docstring similar to the example below.

```python
"""
This module does some really cool stuff!

The FirstClass does this.

The SecondClass does this and more.

:Authors: Yours Truly
:Date: 2015.9.12
"""

import numpy as np

class FirstClass(object):
...
```

##### Class-level Docstrings

Class and method level docstrings are a bit more involved.  For the class docstring start with a short description, skip a line then write a longer description with more detail about the class.  Next identify all the arguments and instance/class variables. Use ``:param <arg name>: <description of argument`` and ``:type <arg name>: <type>`` for arguments in the constructor.  If your class has instance variables use ``:ivar <instance variable>: <description>``.  If you think it's necessary then add some examples of how to use your class.  Use ``.. note::`` directive to highlight something important. They are many other directives, like the note directive, you can find on the Sphinx documentation page (link).  If you want to cite someone work, just ``[<id>]_`` then ``[<id>]`` at the bottom of the docstring after ``:References:``.

```python
class FirstClass(object):
    """
    Short description of the class

    Longer description of the class.  This class implements
    calculations invented by this dude [1]_

    :param arg1: argument one
    :type arg1: int
    :ivar a: instance variable a
    :ivar b: instance variable b

    :Examples:

    A basic example of how to use this class

    >>> test = FirstClass(10)
    >>> test.set_a(5)
    >>> test.a
    5

    .. note:: This is a note

    .. todo:: This is a reminder to do something

    :References:

    .. [1] This Dude. 1921. A pivotable paper on a very cool subject. Journal of
           Awesome Science.
    """
        def __init__(self, arg1):
        
            # instance variables
            self.a = 0
            self.b = 0

        def set_a(val):
        ....
```

##### Method and function-level Docstrings

Method docstrings follow the same general format as the class docstrings.  Short description at the top, then a longer description.  There won't be any instance variables but continue to identify arguments, argument types, return values, and return value types.  Provide some examples and ``.. note::`` , ``.. todo::``, ``.. warning::``, ``.. seealso::``, and/or ``.. math::`` directives if necessary.

```python
def cool_function(a, b, c=5):
    """
    Short description

    Longer description. This function
    returns the sum of the arguments

    .. math:: \sum_{i=a}^{c} x_{i}

    :param a: argument a
    :type a: int
    :param b: argument b
    :type b: int
    :param c: argument c; default value = 5
    :type c: int
    :return: sum of arguments
    :rtype: int

    :Examples:
    
    >>> sum_abc = cool_function(a,b)   

    .. warning:: it's a trap! 
    """
    return a + b + c
```

#### Basic programming conventions
