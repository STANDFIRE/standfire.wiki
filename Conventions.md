## Coding conventions

The conventions we discuss here mostly align with [PEP 0008](https://www.python.org/dev/peps/pep-0008/), the standard style guide for Python code, and [PEP 0287](https://www.python.org/dev/peps/pep-0287/) - the reStructureText Docstring format. Since those documents are quite verbose, we'll cover a more project-specific convention and only tell you exactly what you need to know to get started developing new STANDFIRE tools.

#### Packages and Modules

Both package and modules names are all lowercase.  Use an underscore only if it improves readability. Subpackage name should follow the same convention.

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

```python
# get the last x coordinate in the list
last_x = x[-1]
```

Not

```python
last_x = x[-1] # get the last x coordinate in the list
```

#### Docstrings