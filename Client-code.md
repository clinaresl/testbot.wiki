Table of contents:

[TOC]

# TODO

1. To discuss how the client code can access the database. A few
explanations are given in [Data
Members](#markdown-header-data-members)

2. To discuss how to provide different specifications of the test
files and the database. Most importantly, how to provide files just
giving their full pathname or how to create a file whose contents have
been already parsed and processed.


# Introduction

This wiki page documents how to create client code (or third-party
software) that can use `autobot` for customizing the experimentation
in one way or another.

`autobot` does not only provide services for automating the
experimentation with any executable or parsing any text file. It also
provides `testbot` and `parsebot`, which are implemented as examples
of client code. `autobot` is well designed to be used and extended in
various ways. The following subsections discuss a few particularities
that should be taken into account when creating client code that uses
the facilities provided by `autobot`.

In the following we stick to the usual naming conventions of
Python. In particular, a *module* is defined as "*the basic unit of
code reusability in Python: a block of code imported by some other
code*" (see
https://docs.python.org/2.7/distutils/introduction.html#concepts-terminology). The
term *client code* refers then to *pure Python modules* which are
defined as "*a module written in Python and contained in a single .py
file. Sometimes referred to as a “pure module.*"



# Execution flow

To use the services provided by `autobot` it is first necessary to
create a pure Python module (in a single `.py` file) which is given to
`autobot`. This module shall contain the definition of classes that
invoke the services of `autobot`. Each of these classes can host an
arbitrary number of test methods which can then use the services of
`autobot` through a particular protocol which depends on whether an
executable is given to `autobot` for automating its execution or a
text file is given for parsing its contents.

The execution flow is highly inspired by the definition of *unit
testing framework* which is well spread in many different programming
languages. The following sections describe it in more detail.


## Loading a module

`autobot` processes a python module and executes its contents in a
particular way. To give `autobot` the definition of a module to be
used for the automated experimentation first import `BotMain`
(implemented in `autobot`) from the module:

```
#!python
from autobot.bots import BotMain
```

and then, just simply create an instance of `BotMain` specifying the
python module to use for the automated experimentation and the object
name that implements the various operations to perform. For example,
the following lines are copied from the implementation of the script
`testbot.py`:

```
#!python
if __name__ == '__main__':
    BotMain (module='testbot', classdef=BotTester)
```

Similarly, the following lines are copied from `autobot.py`

```
#!python
if __name__ == '__main__':
    BotMain (module='parsebot', classdef=BotParser)
```

Note that for automatically executing a program, `BotTester` is
used. Likewise, for automatically parsing the contents of a file
`BotParser` shall be employed instead. Optionally, `BotMain` accepts
the definition of a function `cmp` discussed below.

`BotMain` loads the specified module and will be in charge of
processing all classes defined therein provided that they inherit from
`BotTester` (defined in `autobot.bottester`) for automatically running
executables, or that inherit from `BotParser` (whose implementation
can be found in `autobot.botparser`) for automatically parsing files,
ignoring the rest. For all class definitions in the specified module
which are accepted by `BotMain` (i.e., that are descendants of either
`BotTester` or `BotParser`), `BotMain` assumes that tests are
specified in methods whose name starts with `test_`. These methods
shall accept no arguments other than `self`. These methods are
internally sorted by BotMain in lexicographical order unless a
function `cmp` is given to `BotMain`. If `cmp (methodA, methodB)` is
given, then it should return -1, 0 or +1 depending on whether the
first argument is smaller, equal or larger than the second
argument. `methodA` and `methodB` are **method implementations** so
that their names are accessed through `__name__`, e.g.,
`methodA.__name__` returns the name of the method given in first
place.

Other than the `test_` methods in the classes which inherit from
`BotTester` or `BotParser`, `BotMain` accepts two additional methods
per class: `setUp` and `tearDown`. `setUp` is executed only once
before any `test_`. Similarly, `tearDown` is executed only once after
all `test_`.

Summarizing, once a class is accepted by `BotMain`, it automatically
creates an instance of it so that its methods are *bounded*. The
execution goes then through three steps:

1. **Initialization**: implemented in `setUp`. This is the right place
to set up the environment. Typical actions here include parsing the
arguments given to the script, if any (see [Argument
parser](#markdown-header-argument-parser)), or setting up a logger to
be used ---see [Logging services](#markdown-header-logging-services).

2. **Execution**: implemented in the `test_` methods. These are sorted
in lexicographical order unless a `cmp` function is given. `BotMain`
just executes these methods. A specific service provided by `autobot`
which is very likely to be used here is either `BotTester.go` or
`BotParser.go` which fully automates the experimentation or the
extraction of data from text files respectively.

3. **Clean up**: implemented in `tearDown`. This is the right place to
clean up the whole process. Typical actions here include deleting
directories or any intermediate results generated.

The following subsections describe the different execution flows
followed when supporting automated execution or parsing of automated
files.


## Interacting with `BotTester`

As mentioned above, the right place to invoke the services provided by
`BotTester.go` (in the following denoted just as `go`) is the `test_`
method. `go` accepts a good number of arguments, the whole definition
is given below:

```
#!python
def go (self, solver, tstfile, dbfile, timeout, memory, 
        argnamespace=None, output='$index', check=5, 
        directory=os.getcwd (), compress=False,
        logger=None, logfilter=None, 
        prologue=None, epilogue=None,
        enter=None, windUp=None, 
        quiet=False):
```

As it can be seen, there are only five mandatory arguments:

* `solver` is either a single string which gives the full path to a
   executable or a list of strings with the full paths to an arbitrary
   number of executables. If a list is given, `go` executes each
   solver once in succession with regard to the same test cases

* `tstfile` and `dbfile` contain the specification of the test cases
   and the database respectively. These can be given in different
   formats: as a string which contains the full path to the file to
   parse; as a verbatim specification (which is an instance of
   `TstVerbatim` or `DBVerbatim` respectively); or as a file already
   parsed, i.e., as instances of `TstFile` and `DBFile` respectively.

* `timeout` and `memory` specify the allotted computational resources
   in seconds and bytes respectively.

Other optional parameters which can be given to the `go` method are
succintly described below:

* For a discussion of the `argnamespace` argument, see [Argument
  parser](#markdown-header-argument-parser).

* `output` is a string containing a template to be used for giving
  names to the files generated by `autobot` that contain the standard
  output and standard error generated by each `solver`. These
  templates accept *placeholders* which are automatically substituted
  by `autobot`. The default value of `output` is `$index` where $index
  is substituted by the index of every test case so that typical
  filenames are: `000.log`, `000.err`, `001.log`, `001.err`, etc.

* `check` specifies the waiting time between two successive pings to
  the executable. During this time, `autobot` sleeps.

* `directory` is the location in the local filesystem where all data
  is stored. It is the current working directory by default.

* If `compress` is given, all the files generated by `autobot` with
  the standard output and standard error are automatically compressed
  with `bz2`.

* For a discussion of the arguments `logger` and `logFilter` see
  [Logging services](#markdown-header-logging-services).

In this Section the arguments `enter`, `windUp`, `prologue` and
`epilogue` are described. By default they are equal to `None`. In case
they are given a value, it shold be the name of a class that inherits
from `BotAction` (also defined in `autobot.bots`). These classes must
overload `__call__ (self, logger)` so that `autobot` automatically
invokes it. The `logger` is automatically specified by `autobot` and
it will be either the logger specified by the user and given to the
`go` method (see [Logging
services](#markdown-header-logging-services)) or the default logger
implemented in `autobot` if none was given.

Thanks to these arguments, it is possible to implement an interaction
between the `autobot` and the client code in the form of *callbacks*:
`go` executes every solver with every test case invoking different
sections of the client code at certain points. The following pseudode
provides an overview of the interaction:

```
#!python

    for every solver
        invoke enter (logger)
	
        for every testcase
            invoke prologue (logger)
            execute this solver with this testcase
            invoke epilogue (logger)

        invoke windUp (logger)
```

As mentioned above, the classes specified in `enter`, `prologue`,
`epilogue` and/or `windUp` must inherit from `BotAction`. This is not
by chance and doing so enables the `__call__` methods implemented in
them to access a wide variety of data. The data that can be accessed
from these methods is described first. Then, how the logger is handled
within this classes is discussed.


### Data members

The following table describes all variables that can be accessed from
the different classes. An 'x' represents that that variable is
available in that particular class.

| Variable       | Description | `enter` | `prologue` | `epilogue` | `windUp` |
| -------------- | ----------- |:-------:|:----------:|:----------:|:--------:|
| `solver`       | Full path to the solver currently selected | x | x | x | x |
| `tstspec`      | test specification that results from processing `tstfile`. It is an instance of either `TstFile` or `TstVerbatim` | x | x | x | x |
| `dbspec`       | database specification that results from processing `dbfile`. It is an instance of either `DBFile` or `DBVerbatim` | x | x | x | x |
| `itest`        | current test case represented as an instance of `TstCase` |   | x | x |   |
| `timeout`      | allotted time in seconds for every execution | x | x | x | x |
| `memory`       | allotted memory for every execution | x | x | x | x |
| `output`       | template used to generate the name of the files that record the stdout and stderr of every execution |   | x | x |   |
| `check`        | delay in seconds between two successive pings | x | x | x | x |
| `basedir`      | directory where `autobot` creates its folders to store data | x | x | x | x |
| `resultsdir`   | directory where `autobot` stores the output files | x | x | x | x |
| `compress`     | whether compression has been requested or not | x | x | x | x |
| `namespace`    | *Namespace* used by `autobot` (see below) | x | x | x | x |
| `data`         | Data namespace (see below)               |   |   | x | x |
| `user`         | User *Namespace* (see below) | x | x | x | x |
| `param`        | Param *Namespace* (see below)  |   | x | x |   |
| `regexp`       | Regexp *Namespace* (see below) |   |   | x | x |
| `stats`        | dictionary indexed by table name (as specified in the database specification file) that contain *sys* and *admin* data recorded by `autobot` | x | x | x | x |
| `startruntime` | start time expressed in seconds since Epoch |   | x | x |   |
| `endruntime`   | end time expressed in seconds since Epoch |   |  | x |   |

All these variables are accessed in the form `self.var` and their
purpose should be self-explanatory. However, a few words are given
with regard to namespaces and stats.

Namespaces are just structures that can be used to store information
which is indexed by keys of any length. For an in-depth discussion of
namespaces see [[Namespace]]. `autobot` automatically creates a number
of them:

* `namespace`: also known as the *sys* Namespace, it is a private
`Namespace` used by `autobot` mainly for performing string
substitution in the names of the files that record the stdout/stderr
of every execution and also to write data into the database. It is
empty when given to `enter` and it is cleared everytime that
`prologue` is about to be invoked ---so that its contents are unique
per execution.

* `data`: this is the data Namespace which stores: on one hand, data
  parsed from a text file (typically, either the stdout or the
  stderr); on the other hand, the contents of any files within the
  filesystem.

* `user`: this is a Namespace explicitly given to the user to
read/write data in any of the methods `enter`, `prologue`, `epilogue`
and `windUp`. `autobot` does never use it in any way: neither it reads
nor writes nor it clear its contents. It is just specific to user
purposes.

* `param`: this is a namespace where `autobot` records all the
  arguments given to the executable been run. Arguments can be
  accessed in two different ways: either by their name (e.g., if
  `--option value` was given then the key `option` returns `value`) or
  by position (so that `1` is the first, `2` is the second, etc.)

`autobot` only handles an additional namespace which is not exchanged
with these classes: the snippet Namespaces which is specific to store
information for executing Python pure modules when computing data to
write to the database (see [[Snippets]])

Finally, client code can access the *sys* and *admin* information that
will be written to the database. These data come in `stats` which is
just a dictionary indexed by the name of the table. Every entry
consists of a list of tuples where each tuple is a row of the
table. Because the client code receives this structure, it can either
add information (just by adding tuples to the desired datatable) or
removing tuples from it.


### Logging services

As shown above, the methods implemented in `enter`, `prologue`,
`epilogue` and `windUp` are invoked passing the logger used by
`autobot`. Of course, this logger is readily available but it is good
practice to create a child of it so that the user gets a clear
impression where do the next messages come from. To do this, use the
`getChild` service provided by the logging package distributed with
Python.

Consider, for example, the following snippet:

```
#!python
class Enter (autobot.bots.BotAction):
    """
    Bot Action to be executed before every invocation of the solver with the
    very first test case
    """

    def __call__ (self, logger):
        """
        Method invoked before the execution of the solver with the very first
        test case.
        """

	# extend the logger given by autobot and show the values of
        # some variables inherited from BotAction
        childlogger = logger.getChild (self.__class__.__module__ + '.' + self.__class__.__name__)
        childlogger.addFilter (ipc.logtools.ContextFilter ())
        childlogger.debug ("""
 Enter:
 * solver      : %s
 * timeout     : %d seconds
 * memory      : %d bytes
 * check       : %d seconds
 * basedir     : %s
 * resultsdir  : %s
 * compress    : %s
 * namespace   :

%s

 * user namespace:

% s""" % (self.solver, self.timeout, self.memory, self.check, self.basedir, self.resultsdir, self.compress, self.namespace, self.user))
```

## Interacting with `BotParser`

The `BotParser` has been designed and implemented mimicking as much as
possible the design and implementation of the `BotTester`. Therefore,
interacting with `BotParser` follows much the same ideas. In this
section, the main differences are discussed.

As with `BotTester`, `BotParser` provides a `go` method whose
definition is shown below:

```
#!python
    def go (self, txtfile, dbfile, dbname="$name.db", directory=os.getcwd (),
            compress=False, argnamespace=None, output="$name", logger=None, logfilter=None,
            prologue=None, epilogue=None, enter=None, windUp=None,
            quiet=False):
```

Only the following arguments are mandatory:

* `txtfile` is a list of strings with the files to automatically parse
  ---even if there is only one!

* `dbfile` is the database specification file. It can be given in
  different forms: as a verbatim specification (which is an instance
  of `DBVerbatim`) or as a file already parsed ---which is then given
  as an instance of `DBFile`.

All the other arguments are just optional and their discussion is
already provided in the previous section. Remarkably, `prologue`,
`epilogue`, `enter` and `windUp` are used here also so that a specific
control flow (in the form of *callbacks*) can be implemented between
the client code and autobot. The following pseudocode provides an
overview of the interaction:

```
#!python

    invoke enter (logger)
	
    for every file
        invoke prologue (logger)
        parse the contents of this file
        invoke epilogue (logger)

    invoke windUp (logger)
```

### Data members

The following table describes all variables that can be accessed from
the different classes. An 'x' represents that that variable is
available in that particular class.

| Variable             | Description | `enter` | `prologue` | `epilogue` | `windUp` |
| -------------------- | ----------- |:-------:|:----------:|:----------:|:--------:|
| `textfile`           | Path to the text file been parsed            |         |      x     |     x      |          |
| `dbfile`             | Path to the database specification file or verbatim copy of its contents            |    x    |      x     |     x      |    x     |
| `directory`          | directory where `autobot` creates its folders to store data            |    x    |      x     |     x      |    x     |
| `startfullparsetime` | number of seconds elapsed from Epoch when the whole parsing started            |         |      x     |            |          |
| `startparsetime`     | number of seconds elapsed from Epoch when just the process of parsing the file started            |         |            |     x      |          |
| `endparsetime`       | number of seconds elapsed from Epoch when just the process of parsing the file ended            |         |            |     x      |          |
| `namespace`          | *Namespace* used by `autobot` (see above)            |    x    |      x     |     x      |    x     |
| `data`               | Data *Namespace* (see above)            |         |      x     |     x      |    x     |
| `user`               | User *Namespace* (see above)            |    x    |      x     |     x      |    x     |


### Logging services

As in the case of `BotTester`, a logger is passed also to the
`__call__` methods implemented in `enter`, `prologue`, `epilogue` and
`windUp` and they can be used as discussed there.


# Argument parser

Among other data, `autobot` automatically writes the arguments along
with the values given to the script that uses the `autobot`. To enable
this facility, the method `go` shall be given an `argnamespace`. This
should be a namespace as those generated by
[`argparse`](http://docs.python.org/2.7/library/argparse.html?highlight=argparse). As
a result, in case the client code creates a parser, it should pass a
reference to the result of parsing the arguments with
[`argparse`](http://docs.python.org/2.7/library/argparse.html?highlight=argparse).

It is important to remark that `autobot` does not provide any argument
parser by default.



# Logging services

If the client code creates its own logger, then it can pass it to the
`go` method. If a logger is passed to the `go` method then `autobot`
creates a child of it. Otherwise, if none is passed (even if the
client code created a logger), `autobot` sets up a very simple one.

`testbot.py` (which is nothing more and nothing less than an example
of a client code that uses `autobot`) currently defines its own logger
in the `setUp` method of its class `TestBot` (which inherits from
`BotTestCase`, see Section [Loading a
module](#markdown-header-loading-a-module)) as follows:

```
#!python

        # --- logging

        # configure the main logger
        configure_logger (self.args.directory, self.args.logfile, self.args.level)
        self.logger = logging.getLogger (self.__class__.__module__ + '.' +
                                         self.__class__.__name__)
        self.logger.addFilter (ContextFilter ())
```

where `configure_logger` creates either a file or stream handler
depending on its args:

```
#!python

def configure_logger (directory, logfile, level):
    """
    opens a file in write mode in the specified directory in case a logfile is
    given. If not, it creates a basic logger. Messages above the given level are
    issued
    """

    # create the log file either as a file stream or a stream handler
    if (logfile):

        # if a filename is specified, append the current date and time
        logfilename = logfile + '.' + datetime.datetime.now ().strftime ("%y-%m-%d.%H:%M:%S")
        logging.basicConfig (filename=os.path.abspath (os.path.join (directory, logfilename)),
                             filemode = 'w', level=level,
                             format="[%(asctime)s] [%(user)10s@%(node)s] [%(name)s] %(levelname)s\n%(message)s\n")

    else:
        logfilename = ''
        logging.basicConfig (level=level,
                             format="[%(asctime)s] [%(user)10s@%(node)s] [%(name)s] %(levelname)s\n%(message)s\n")
```

Note that this logger requires additional information to be passed in
the node and user records. They can be automatically passed with a
`logging.Filter` like the following:

```
#!python

class ContextFilter(logging.Filter):
    """
    defines contextual information to be passed to other modules
    """

    def filter(self, record):
        """
        Defines the additional information (node and user) that is set up in the
        logger configuration
        """

        record.node = socket.gethostname ()
        record.user = getpass.getuser ()
        return True
```

