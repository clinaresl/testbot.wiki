Table of contents:

[TOC]

# Dependencies

There is, currently, only one dependency with third-party software: ply-3.4 which can be retrieved from http://www.dabeaz.com/ply/


# Monitoring

Neither testbot nor autobot record information about what instances are successfully solved and which not. This should be done by the user and data should be written to the database.


# Output

testbot captures the stdout of the solver but not the stdout of its children. And it cannot, indeed! The question is that it is its parent (the solver invoked by the testbot) who has to properly forward the standard output of its children. In general, *testboot tries to make as little assumptions about the behaviour of the solvers as possible*.


# Processes

The timeline might not be accurate if the solver does not terminate its children properly ---if it does not kill them then the os will keep them alive until the solver dies and the testbot will write the end time of the children the same endtime of the solver though the children might have become zombie processes.

Also, testboot, cannot properly measure memory. In particular, it computes the sum of the memory used by the solver and its children but they might be sharing memory and, instead, it will sum this memory several times.


# Client code

See [[Client code]]


# Namespaces

See [[Namespace]]


# Regexps

See [[Regexps]]


# Snippets

See [[Snippets]]


# Publications

See [[Publications]]
