#Contents

* [Installing python](#installing-python)
* [Strings] (#strings)
* Python enhancement Proposal (PEP)
* Operator
* Data types
* Modularity
* Scope
* Regular Expression (RE)
* Comprehension
* Desktop application
* packaging and distribution

##Installing python

* Install python msi 64 bit version from the python.org and add the following paths in the path of environment variables:
  `C:\Python34;C:\Python34\Scripts`
* In the cmd, type python and we will see REPL 

##Strings
* Strings are the immutable list of chararcters.
* Python strings are unicode capable
* Hexadecimal code point to a unicode
* We can directly use any strings literals or an hexadecimal code point for that with hexpoint prefix by \u
```python		
     >>> "vi er s\u00e5"
     mvi er så'
 ```
* we can use \x followed by two character hexadecimal string(eg, '\xe5' or escape octal string ( eg, '\345')
```python
    	>>> '\xe5'
	  'å'

```
* The default source code encoding in python3 is UTF-8



