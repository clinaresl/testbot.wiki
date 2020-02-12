Table of contents:

[TOC]

# Introduction

Snippets are an additional service provided by autobot for
manipulating data. They consist of Python code that is invoked to
generate data that can then be inserted into the database. They
receive as input different variables that have to be provided by
autobot.


# Definition

Snippets are provided by the user in the database specification
file. The BNF definition is given below:

```
snippet : SNIPPET ID outputvars EVAL FILEVAR
        | SNIPPET ID inputvars outputvars EVAL FILEVAR

inputvars : input_statement
          | input_statement inputvars

input_statement : type ID EQ variable

outputvars : output_statement
           | output_statement outputvars

output_statement : RETURN ID
                 | RETURN keyword ID

keyword : STATIC
        | VOLATILE

```

For example, the following section defines a snippet which takes a
string containing the name of the file parsed by `parsebot`,
capitalize it and return the result:


```
#!python

snippet capitalize
	text filename = sys.name        # name of the file been parsed
	return filename                 # filename capitalized
	eval file../problemid.py

```

The processing is stored in file `./problemid.py` which is shown next:

```
#!python

# use the service 'capitalize' provided by the Python library string
import string

# capitalize the string given in the Python variable filename
filename = string.capitalize(filename)

```


# Usage

Snippets can receive any number of input variables which, of course,
have to be available within autobot. This includes all variables
automatically handled by it (e.g., *sys* variables), which are
introduced in [[Variables]] and the result of any regular expressions
which, of course, can contain an arbitrary number of contexts. For a
full description of regular expressions and contexts see [[Regexps]].

The example shown in the previous section retrieves in variable
`filename` the result of capitalizing the name of the file been parsed
by `parsebot`. The filename is stored in the sys variable `sys.name`
which is casted to the text type. As a result, a string is given to a
Python environment which contains a string with the value of the sys
variable `sys.name`in the Python variable `filename`.

Finally, it is possible to refer to the results of the evaluation of
the Python snippet just writing `capitalize.filename` where the first
part refers to the name of the snippet and the second to the
particular (returned) value to access, i.e., `capitalize.filename`
stands for the value returned in variable `filename` as defined in the
snippet `capitalize`.


## Variables

The snippets consider two types of variables: *input* and *output*
variables.

### Input variables

The first are used to set up the Python environment where the snippet
is evaluated. This means that they already exist and are correctly
initialized with the desired values when evaluation begins. They are
identified by a declaration type statement which includes the type,
variable name and value assigned, in this order. 

autobot automatically recognizes the following types: `integer`,
`real` and `text`. Additionally, any variable can hold either a scalar
value or a list. In case a list is given, the type refers to the type
of every item which should be all the same. 


### Output variables

The output variables are used to determine what variables are
available in the database configuration file. They are preceded by the
keyword `return` in the database configuration file. These variables
can be created within the Ptyhon snippet or they can be input
variables, whose value might have changed or not.

There is no need for the Python snippet to include any return
statement. autobot automatically retrieves the values of all Python
variables that have been requested with the keyword `return`.

Note that the type of output variables is not specified anywhere in
the snippet declaration. In fact, the values returned might be casted
to any particular type ---either scalars or lists. The type to use is
explicitly specified in the column of the database that shall include
its value ---see Section [[]] for more details. To this end, the
following syntax should be used `snippet-name.snipper-variable`.

For a discussion of *static* versus *volatile* output variables, see
Section [[Static vs. Volatile variables]]


## Combined use of Snippets and Regexps

As mentioned above, snippets can access any variable available within
autobot. This includes also expressions that can be evaluated by it. A
useful example of such expressions are regular expressions with and
without contexts.

Consider the following example:

```
#!python

# regular expression to parse the problemid from the filename
regexp filename
       "(?P<id>[0-9]+)_ibs1_1.out"

snippet problemid
	integer index = sys.name/filename.id   # index of the current file
	return index                           # effective problem id
	eval file../problemid.py

```

This snippet receives an integer value, manipulate it and return
it. Again, this example assumes that `parsebot` is been used since it
uses the variable `sys.name` which contains the name of the file been
parsed. Instead of directly assigning the value of `sys.name` to the
input variable `index` (as in the previous example), it is processed
with the regular expression `filename` shown also above. The result is
then casted to the integer type (as specified in the snippet
definition) and the result is given to the Python snippet. For
example, if parsebot is invoked over the file named `11_ibs1_1.out`,
the sys variable `sys.name` holds exactly that string. When given to
the regexp `filename` it matches the string `11` to the group `id` so
that `sys.name/filename.id` returns the string `11`. As specified in
the snippet, it is then casted as an integer value (11) and assigned
to the Python variable `index`.

The contents of file `problemid.py` are shown below:

```
#!python

index = index - 1

```

\noindent so that upon evaluation of this snippet, the value returned
is 11-1=10. This value can be accessed from the definition of any
table with the syntax `problemid.index` and casted to any type
---i.e., not necessarily an integer as originally defined.


## Static vs. Volatile variables

By default, all output variables are considered to be *static*, i.e.,
that their value depends only upon the value of the input
variables. This means that the same snippet is evaluated only once if
it is used with the same values of the input variables.

In case the value of an output variable is not determined by the
values of the input variables, then it is considered to be
*volatile*. Examples of *volatile* variables include random numbers or
the precise current time. When the keyword `volatile` precedes the
name of the output variable, the evaluation of the snippet is enforced
every time it is invoked.
