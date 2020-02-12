Table of contents:

[TOC]

# Introduction

Namespaces provide means for storing and exchanging information in a
structured way. They allow both the definition of attributes indexed
with either *single-valued* and *multi-valued* keys. The former are
denoted as *single attributes* and the latter are termed as *multi
attributes*.

From a generic point of view, Namespaces extend dictionaries by
providing additional abilities to map items from an origin set of any
cardinality onto items of an image set of an arbitrary
cardinality. They do effectively implement injective, surjective and
bijective functions.

Items in the origin set are characterized with a *key*. Items in the
image set are characterized with a *component* that refers to the
semantics of the values stored. 

Consider a function f: O^n -> I^m, n,m>=1, that maps *n*-dimensional
tuples onto *m*-dimensional values: *f* is the *component*; *keys* are
required to be tuples of length *n*; *values* are python objects of
length *m*.

If the keys are single-valued then they are accessed as ordinary
attributes, i.e., `namespace.f`. Note that in this case the key is
absolutely unnecessary since values are uniquely identified by its
*component*. In this case, keys shall be given as strings.

If the keys are multi-valued then they are accessed as ordinary
dictionaries, i.e., `namespace.f [key]`. When using multi attributes,
keys shall be given as tuples. In this case, Namespaces can be either
*named* or *unnamed*. By default, they are unnamed unless
`setkeynames` is used. Advantages of named multi key functions are:

* **random access**: items of the image set can be inserted by randomly
accessing the keys with a dictionary with `setattr`

* **projections**: Namespaces provide additional services to project
subsets of keys over the original set of keys for retrieving keys,
values and/or items.


# Initialization

Namespaces are created just by importing the Namespace and creating an
instance of it

```
#!python

from namespace import Namespace
namespace = Namespace ()
```

Upon creation, `namespace` can start holding both single and multi
attributes. Both operations can be done either textually or
programmatically. 

Alternatively, it is possible to provide a number of assignments
during initialization of the namespace in the form `attribute=value`
where `value` is a python object if *attribute* is a single attribute
and it is a dictionary indexed by tuples if it is a multi attribute:

```
#!python

from namespace import Namespace
test = Namespace (slot1=10, slot2='hi there', slot3=[1,2,3,4.0,'end'],
                  slot4={(0,0,0):0, (0,0,1):1, (0,1,0):2, (0,1,1):3, (1,0,0):4})

test.slot1
10
test.slot2
'hi there'
test.slot3
[1, 2, 3, 4.0, 'end']
test.slot4
{(0, 0, 0): 0, (0, 0, 1): 1, (0, 1, 0): 2, (0, 1, 1): 3, (1, 0, 0): 4}
test.slot4 [(0,1,1)]
3
```

# Reading and writing data

Both single and multi attributes are handled much in the same way. The
following subsections show how to write and retrieve data from a
namspace.

## Single attributes

Single attributes can be initialized just by giving a value to a
particular attribute as shown below. Keys shall be given as
strings. Single attributes can hold any Python object:

```
#!python

# assigning scalars
namespace.cputime = 9.89
namespace.wctime = 10.02
namespace.vsize = 107.86
namespace.time = "2014-02-19 21:46:02.556"

# assigning non-scalars
namespace.plan_length = [43, 39, 16, 15]
namespace.cost = [52, 43, 18, 16]

# assignming arbitrary objects
class myObject:
    def __init__ (self, n, m):
        self.n = n
        self.m = m

namespace.object = myObject (12,13)
```

Of course, this is possible only if the name of the attribute is known
beforehand. Single attributes can be initialized also programmatically
using either *item assignment* or `setattr`:

```
#!python
namespace ['temperature'] = 173.18
namespace.setattr ('pressure', 2.09)

namespace ['anotherObject'] = myObject (1, -2)
namespace.setattr ('lastObject', myObject (0,0))
```

Once single attributes have been initialized their values can be
retrieved in various ways: either textually using the attribute
notation or programmatically using item selection or with the
`getattr` service as shown below:

```
#!python

# --- textually
# retrieving data using the attribute directly
namespace.cputime
9.89
namespace.time
'2014-02-19 21:46:02.556'
namespace.object
<__main__.myObject instance at 0x1fe9ab8>
(namespace.object.n, namespace.object.m)
(12, 13)

# --- programmatically
# retrieving data using item selection
namespace ['vsize']
107.86
namespace ['cost']
[52, 43, 18, 16]
namespace ['anotherObject']
<__main__.myObject instance at 0x1fe9b90>

# retrieving data using the getattr service
namespace.getattr ('cputime')
9.89
namespace.getattr ('plan_length')
[43, 39, 16, 15]
namespace.getattr ('lastObject')
<__main__.myObject instance at 0x1fe9c68>
```

If the attribute is directly specified (e.g., as in namespace.cputime)
and it does not exist, `Namespace` automatically initializes a multi
attribute ---see [Multi attributes](#markdown-header-multi-attributes)
below. To circumvent this behaviour, *item selection* and `getattr`
automatically raise an exception in that case:

```
#!python
namespace ['I do not exist']
AttributeError: 'Namespace' object has no attribute 'I do not exist'
namespace.getattr ('I do not exist')
AttributeError: I do not exist
```


## Multi attributes

Multi attributes are initialized and handled in a similar way to
single attributes. The main difference is that data is now indexed by
a key that shall be given as a tuple of hashable objects (such as
integers or strings)

Interestingly, if a non-existing attribute is required, Namespaces
automatically create a multi attribute:

```
#!python

# implicit declaration of multi attributes
n.new_slot
{}
```

`Namespace` returns an empty dictionary because multi attributes are
represented indeed as dictionaries. It is possible to circumvent this
behaviour using either *item selection* or `getattr` ---see [Single
attributes](#markdown-header-single-attributes).

The following examples show how to initialize multi attributes:

```
#!python

# assigning scalars indexed by keys of length two
n.expanded_nodes [(10, 36)] = 2
n.expanded_nodes [(10, 37)] = 8
n.expanded_nodes [(11, 36)] = 10
n.expanded_nodes [(11, 37)] = 45

# assigning non-scalars indexed by keys of length three
n.val_results [('cgamer', 'parking', '000')] = ['Valid', 'Processed', 102, 89]
n.val_results [('cgamer', 'parking', '001')] = ['Valid', 'Processed', 117, 115]
n.val_results [('cgamer', 'parking', '002')] = ['', 'Unprocessed', -1, -1]
n.val_results [('cgamer', 'parking', '003')] = ['Invalid', 'Processed', -1, -1]
```

Once multi attributes have been initialized their contents can be
retrieved in various ways, either textually or programmatically:

```
#!python

# ---textually
# multi attributes can be accessed providing the key or not
n.expanded_nodes
{(10, 36): 2,
 (10, 37): 8,
 (11, 36): 10,
 (11, 37): 45}
n.expanded_nodes [(11,36)]
10

# ---programmatically
n ['expanded_nodes']
{(10, 36): 2,
 (10, 37): 8,
 (11, 36): 10,
 (11, 37): 45}
n ['expanded_nodes'] [(11,36)]
10
```

Note that in this case it is not allowed to use `getattr` directly as
in the case of single attributes. Multi attributes shall be *named*
for `getattr` to be applicable. See [Random
access](#markdown-header-random-access).

Finally, `values` can be used to obtained an iterable list of all
values stored in a particular multi attribute:

```
#!python
n.values ('expanded_nodes')
[2, 8, 10, 45, 58, 319]

n.values ('val_results')
[['Valid', 'Processed', 102, 89],
 ['Valid', 'Processed', 117, 115],
 ['', 'Unprocessed', -1, -1],
 ['Invalid', 'Processed', -1, -1],
 ['Valid', 'Processed', 217, 193],
 ['Valid', 'Processed', 206, 188]]
```

# Membership and Iterators

Membership can be easily checked with `in`:

```
#!python

# checking membership of single attributes
'cputime' in n
True

# checking membership of multi attributes
'val_results' in n
True
```

Likewise, `Namespace` provides an iterator over the attributes defined
in the namespace in spite of whether they are single or multi
attributes:

```
#!python

# print the names of all attributes currently defined in the namespace
for iattr in n:
    print iattr

cputime
wctime
vsize
time
plan_length
cost
temperature
pressure
anotherObject
lastObject
new_slot
expanded_nodes
val_results
```

Note that iterators iterate over the list of attributes so that they
do not iterate over the contents of multi attributes. Since these are
represented as ordinary dictionaries, it is possible to manually
iterate over them if needed:

```
#!python

# iterate over all attributes of this namespace
for iattr in n:

    # check whether this is a multiattribute or not
    if isinstance (n [iattr], dict):

        # yes, it is, then iterate over its items
        for ikey, ival in n [iattr].items ():
            print iattr, ikey, ival

expanded_nodes (10, 37) 8
expanded_nodes (11, 36) 10
expanded_nodes (10, 36) 2
expanded_nodes (11, 37) 45
val_results ('cgamer', 'parking', '003') ['Invalid', 'Processed', -1, -1]
val_results ('lama-2011', 'pegsol', '001') ['Valid', 'Processed', 206, 188]
val_results ('cgamer', 'parking', '000') ['Valid', 'Processed', 102, 89]
val_results ('lama-2011', 'pegsol', '000') ['Valid', 'Processed', 217, 193]
val_results ('cgamer', 'parking', '001') ['Valid', 'Processed', 117, 115]
val_results ('cgamer', 'parking', '002') ['', 'Unprocessed', -1, -1]
```

Likewise, `len` returns the number of attributes in the namespace in
spite of them been single or multi attributes. 


# Deletion

Since `Namespace` uses item selection (`n [f]`) and attribute notation
(`n.f`) interchangeably both for single and multi attributes,
attributes can be deleted using also both forms:

```
#!python

# deleting single attributes
del n.cputime
del n ['plan_length']

# membership can be checked as usual
'cputime' in n
False
'plan_length' in n
False

# deleting multi attributes
del n.expanded_nodes
del n ['val_results']

# check these attributes do not show up anymore
'expanded_nodes' in n
False
'val_results' in n
False
```

Since multi attributes are just implemented as dictionaries indexed by
an attribute name, particular keys can be easily deleted as usual:

```
#!python

# do not delete a multi attribute but its keys
del n ['expanded_nodes'] [(10,36)]
del n.expanded_nodes [(10,37)]

# show that these keys have been effectively removed
n.expanded_nodes
{(11, 36): 10,
 (11, 37): 45}
```

Note, however, that deleting all keys of a multi attribute does not
remove the multi attribute itself. It will not be removed from memory
and it will be just left as an empty multi attribute.


# Other services

`Namespace` provides support for two additional services which are
also available in standard dictionaries: `clear` and `update`.

`clear` removes all its attributes and restores its contents to their
original state.

```
#!python

# clear all contents of a namespace
n.clear ()

# check it contains no attributes
len (n)
0
```

`update` accepts an arbitrary number of namespaces and it updates the
contents of the current namespae with the contents of those
namespaces. Updating happens *destructively* so that if other
namespaces contain attributes which are present in this namespace,
these get replaced:

```
#!python

# create a new namespace
n=Namespace ()

# initialize its contents with two single attributes and one multi
# attribute with two values
n.slot1=1
n.slot2=2
n.slot3 [(1,2)]=3
n.slot3 [(2,2)]=4

# show its contents
In [7]: print n
 * Single attributes: 
 	+ slot1                : 1
 	+ slot2                : 2

 * Multi attributes: 
	+ slot3                :
		 key names: None
		 (1, 2)               : 3
		 (2, 2)               : 4

# create a second namespace
other1=namespace.Namespace ()

# initialize its contents with two single attributes and one multi
# attribute with two values. Note that slot1 and one of the values of
# slot3 clash with n
other1.slot1=10
other1.slot4 = 20
other1.slot3 [(1,1)]=2
other1.slot3 [(2,2)]=8

# update the contents of n with the contents of this namespace
n.update (other1)

# show the final contents of n

# regarding the single attributes: slot1 gets updated; slot2 is
# unaffected and slot4 is added

# regarding the multi attributes: slot3[(2,2)] is updated;
# slot3[(1,1)] is added and slot3[(1,2)] is unaffected

print n
 * Single attributes: 
 	+ slot1                : 10
 	+ slot2                : 2
 	+ slot4                : 20

 * Multi attributes: 
	+ slot3                :
		 key names: None
		 (1, 2)               : 3
		 (1, 1)               : 2
		 (2, 2)               : 8
```

# Special operations with multi attributes

Multi attributes can be either *named* or *unnamed*. A multi attribute
is said to be *named* if its keys have been given a name with
`setkeynames`:

```
#!python
n.setkeynames ('expanded_nodes', 'depth', 'f')
```

These statements shall be literally interpreted as follows: *when
writing data into `expanded_nodes` data is indexed by two values where
`depth` denotes the first and `f` denotes the second one*. 

These names can be obtained with `getkeynames`:

```
#!python
n.getkeynames ('expanded_nodes')
('depth', 'f')
n.getkeynames ('val_results')
[]
```

where an empty list indicates that the specified multi attribute is
*unnamed*. 

Naming multi attributes enables additional operations: *random access*
and *projections* explained below.


## Random access

If the keys of a multi attribute have been given a name (so that the
multi attribute is said to be *named*), it is then feasible to access
data within the multi attribute providing the keys in random order
using a dictionary with `getattr` or `setattr`:

```
#!python

# in the following statements both terms access the same value but
# whereas the left one accesses keys in a fixed order the right one
# accesses them in random order with a dictionary 

n ['expanded_nodes'] [(11, 36)] == n.getattr ('expanded_nodes', {'f':36, 'depth':11})
True
```

`getattr` requires the user to provide a full specification of the
index. If the given dictionary provides additional keys they are ignored.

```
#!python

# if the dictionary misses some keys a KeyError exception is raised
# where the missing key is specified:
n.getattr ('expanded_nodes', {'f':36})
KeyError: 'depth'

# the key 'x' does not exist in the multi attribute 'expanded_nodes'
# and therefore it is fully ignored
n.getattr ('expanded_nodes', {'f':36, 'depth':11, 'x': 101})
10 
```

Likewise, it is feasible to add values to multi attributes accessing
the keys randomly using a dictionary with `setattr`:

```
#!python

# expanded_nodes [(12, 36)] = 58
n.setattr ('expanded_nodes', key={'depth': 12, 'f': 36}, value=58)

# expanded_nodes [(12, 37)] = 319
n.setattr ('expanded_nodes', key={'depth': 12, 'f': 37}, value=319)

# shown them all
n.expanded_nodes
{(10, 36): 2,
 (10, 37): 8,
 (11, 36): 10,
 (11, 37): 45,
 (12, 36): 58,
 (12, 37): 319}
```

## Projections

While `getattr` requires the user to fully characterize the key
defined in a multi attribute, truth is that it would be desirable to
access data upon the values of a subset of the keys. `Namespace`
provides the following services for performing *projections* over keys
and/or values: `keys` and `items`.

First, keys can be projected with `keys (attribute, *keys)`. If no
keys are given, then all are used by default:

```
#!python

# projecting the keys over a subset of the original set of keys:
n.keys ('expanded_nodes', 'f')
[(36,), (37,), (36,), (37,), (36,), (37,)]

n.keys ('expanded_nodes', 'depth')
[(10,), (10,), (11,), (11,), (12,), (12,)]

# The first two statements are identical: if no keys are specified all
# of them are used
n.keys ('expanded_nodes')
[(36, 10), (37, 10), (36, 11), (37, 11), (36, 12), (37, 12)]

n.keys ('expanded_nodes', 'f', 'depth')
[(36, 10), (37, 10), (36, 11), (37, 11), (36, 12), (37, 12)]

# Note that keys are returned in the same order they are
# specified. The following statement reverses the order of the keys
n.keys ('expanded_nodes', 'depth', 'f')
[(10, 36), (10, 37), (11, 36), (11, 37), (12, 36), (12, 37)]
```

Likewise, `items` returns tuples *(key, value)*. Again, keys are
computed in the same order they are given. If none is specified all of
them are used by default:

```
#!python

# projection of keys over a subset of the original set of keys along
# with their values:
n.items ('expanded_nodes', 'depth')
[((10,), 2), ((10,), 8), ((11,), 10), ((11,), 45), ((12,), 58), ((12,), 319)]

n.items ('expanded_nodes', 'f')
[((36,), 2), ((37,), 8), ((36,), 10), ((37,), 45), ((36,), 58), ((37,), 319)]

# As in the previous case, if no keys are specified they are all used
# implicitly
n.items ('expanded_nodes')
[((10, 36), 2),
 ((10, 37), 8),
 ((11, 36), 10),
 ((11, 37), 45),
 ((12, 36), 58),
 ((12, 37), 319)]

n.items ('expanded_nodes', 'depth', 'f')
[((10, 36), 2),
 ((10, 37), 8),
 ((11, 36), 10),
 ((11, 37), 45),
 ((12, 36), 58),
 ((12, 37), 319)]

# It is also possible to modify the order of the keys as shown below:
n.items ('expanded_nodes', 'f', 'depth')
[((36, 10), 2),
 ((37, 10), 8),
 ((36, 11), 10),
 ((37, 11), 45),
 ((36, 12), 58),
 ((37, 12), 319)]
```

In general, it should be preferred to use the methods `keys`, `values`
(discussed above in Section [Multi
attributes](#markdown-header-multi-attributes)) and `items` provided
by `Namespace` instead of those provided by the dictionaries that
implement the multi attributes. This is, the following notation:
`n.keys (attr)` should be preferred over `n [attr].keys`. The reason
is that the methods `keys`, `values` and `items` are *guaranteed to
return values in the same order* so that data can be coupled.
