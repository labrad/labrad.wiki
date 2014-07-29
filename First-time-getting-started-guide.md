This guide is not complete. It is under active development. For now, please direct all questions toward any of the listed developers of this organization. To make your life a little easier, here's my email

sank@physics.ucsb.edu

----------------------------------------------

We assume that you're here because you heard that LabRAD can make your life in the lab easier and more fun.
This is true. However, it's also quite possible that you don't really know what LabRAD is, much less how to use it.
This guide introduces LabRAD, describes typical use cases, and gets you from zero to running a simple experiment through an interactive tutorial.

### What problem does LabRAD solve?

1. Lab experiment.
1. Multiple pieces of hardware.
1. Need to write script to tell hardware what to do, and save results to disk.
1. Could use LabVIEW
    1. Yuk.
1. Ok seriously though, if you write your entire control system as a monolithic program you have several problems.
    1. Likely that developers will not make parts modular.
    1. Cannot stop one part of program without stopping the whole thing.
    1. Have to use LabVIEW everywhere (and C libs).
1. LabRAD allows you to do the following:
    1. Break your entire code base into independent modules which talk to each other via network connection.
    1. Write those modules in whatever language you want (current LabRAD implementations exist for LabVIEW, Java, Delphi, and python).
    1. Use an enormous existing set of modules for things like GPIB devices, or saving data to disk.

### What is LabRAD (and so can you!)

At the most basic level, LabRAD is a protocol which allows programs to talk to one another.
It is a ["remote procedure call" protocol](http://en.wikipedia.org/wiki/Remote_procedure_call).
That means that one program can ask another one to run a function with specified arguments, and then return the result.
Here's a simple use case.
Suppose I live in Goleta California and because my rent is so high, I can't afford a fast computer.
I need to compute the square root of 2, but it would take me too long.
You have a really fast computer, and you don't mind if I ask it to do the computation for me.
You run a LabRAD server on your machine which exposes a `sqrt` function.
I tell my program to send your program a request to `sqrt` with argument `2`.
Your server receives the request, computes the result, and sends the answer back to my program.
LabRAD is the common language that allows this interaction to take place.

### Set up the Manager

### Set up a client

### Talk to the manager

For example, just use the `echo` setting on the manager.

### Run a server and talk to it

### Do something useful

For example, we could write a server which pretends to be a GPIB device and have the user send commands to it. It would be pretty easy to make GUI to show the front panel of a device, or something like that.

### Data Vault

This is important enough that we should probably introduce it here.

[Back to Main Wiki](https://github.com/LabRAD/LabRAD/wiki)