# LabRAD Guide

## Introduction

[LabRAD](http://en.wikipedia.org/wiki/LabRAD) is an open source experimental control software developed by John Martinis [group](http://web.physics.ucsb.edu/~martinisgroup/software.shtml) at UCSB.  It was designed to be modular in order to scale well to deal with the complexity of modern quantum computing experiments. The software is broadly applicable beyond quantum computing efforts and is compatible with all major operating systems. This wiki is meant to provide a tutorial on how to use LabRAD and to facilitate sharing resources across all of the LabRAD users.

LabRAD is currently being used in the following labs:
* John Martinis [Group](http://web.physics.ucsb.edu/~martinisgroup/index.shtml), UCSB
* Hartmut Haeffner [Group](http://www.physics.berkeley.edu/research/haeffner/), UC Berkeley
* Wes Campbell [Group](http://campbellgroup.physics.ucla.edu/), UCLA

## Getting Started

* Read about the [advantages](http://sourceforge.net/apps/trac/labrad/wiki/Introduction) of using LabRAD for experimental control.
* Learn about the LabRAD [structure](wiki/LabRAD-structure).
* Follow the installation [instructions](wiki/Installation-instructions).
* [Install](wiki/NewExperiment) some basic servers and clients to start storing data and plotting it
* Complete the [tutorial](wiki/#tutorial) on how to write LabRAD servers and clients.
* Setting up supporting [lab infrastructure](wiki/Lab_Infastructure)

## Tutorial

Twisted tutorial: http://krondo.com/blog/?page_id=1327

Start using [node](wiki/Node-Server) server to launch other servers 

How to use [Units](wiki/Units-in-LabRAD)

How to use [Signals](wiki/Signals-in-LabRAD)

Advanced Twisted [Concepts](wiki/Advanced-Twisted)

Learn more about the LabRAD [Manager](wiki/Labrad manager)

Learn more about the [LabRAD Registry](wiki/Labrad Registry)


Writing GUI [Clients](wiki/Writing-Gui-Clients)

Writing LabRAD Servers [Basic](wiki/Writing-LabRAD-Servers-(Basic\))


[Testing LabRAD servers](wiki/Testing-LabRAD-Servers)

##Topics:

* @setting, description for variables, upper/lower case
* @inlinecallbacks
* yield
* context
* how to write experiments

## Client Descriptions

Semahpore [Client](wiki/Semahpore-Client)

Drift Tracker Gui [Client](wiki/Drift-Tracker-Gui-Client)

Switch Control [Client](wiki/Switch-Control-Gui-Client)

DDS Control [Client](wiki/DDS-Control-Gui-Client)

## Server Descriptions

Node [Server](wiki/Node-Server)

Registry [Server](wiki/Registry-Server)

Serial [Server](wiki/Serial-Server)

APT Motor [Server](wiki/APT-Motor-Server)

Andor Server [Server](wiki/Andor-Camera-Server)

Pulser [Server](wiki/Pulser-Server)

Multiplexer [Server](wiki/Multiplexer-Server)

Data Vault [Server](wiki/Data-Vault-server)

**GPIB Servers** 

Framework:
* GPIB Bus [Server](wiki/GPIB-bus-server)
* GPIB Device Manager

Device Servers:
* Agilent 33220A
* Agilent E3633A
* Agilent N5747A
* Keithley 2100
* Keithley 2110
* Rigol DG4062
* Rohde&Schwarz SMB100A
* Tektronix TDS2014C
* Tektronix TDS1002B
* Thorlabs PM100A



## Resources

This section provides a centralized collection of LabRAD and related resources.

You can read more about the LabRAD in the developer's [introduction](http://sourceforge.net/apps/trac/labrad/wiki) and a [thesis](http://web.physics.ucsb.edu/~martinisgroup/theses/Ansmann2009.pdf) describing the ideas. The developer's code is maintained in separate repositories for [LabRAD manager](http://sourceforge.net/projects/labrad/?source=directory), [pylabrad sourceforge](http://sourceforge.net/projects/pylabrad/?source=recommended) along with a [guide](http://sourceforge.net/apps/trac/pylabrad/) for writing servers and clients in python, [pylabrad git](https://github.com/maffoo/pylabrad), [LabRAD Modules](http://sourceforge.net/projects/labradmodules/?source=recommended) and [LabRAD for Delphi](http://sourceforge.net/projects/labrad4delphi/?source=recommended).

* [labrad SourceForge Wiki] (http://sourceforge.net/apps/trac/labrad/wiki)
* [pylabrad SourceForge Wiki] (http://sourceforge.net/apps/trac/pylabrad/)

* Excellent [tutorial](http://git-scm.com/book) on using Git for version control.