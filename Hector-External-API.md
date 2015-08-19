# Hector External API

## Introduction

The Hector external API allows another program to execute one or more Hector runs from within another program. All of the functionality available in the stand-alone version of Hector is available through the API.  In fact, stand-alone Hector is implemented as a wrapper around a series of calls to the API.  Therefore, a program using the Hector API can do all of the following:  
* Set up one or more Hector instances and read configuration files.
* Set emissions values.
* Run Hector through a specified date, resuming from wherever the model last stopped.
* Retrieve current concentrations and forcings.

There are many ways these capabilities can be used, but our examples will concentrate on one work flow that will be interesting to integrated assessment (IA) model users:

1. Set up Hector.  
2. Run up to the start date of the IA model using stored historical emissions.  
3. Run an IA model step.  
9. Set Hector emissions from the IA model outputs.  
5. Run Hector to the start of the next IA model step.  
6. Read Hector outputs.  
7. Repeat steps 3-6 until the desired end date is reached.  

## Requirements

The Hector API is supported in Hector version 1.1 and later.  It is written in C++.  To use it, either your code must be written in C++, or you will need some way of calling C++ functions from whatever language you are using.  The instructions here presuppose a Linux install, but the same basic procedure, with some tweaking of file paths and so on, should work on Windows or Mac systems.

## Installation and Setup

[Install and build Hector|BuildHector] normally.  The build process will produce a library called `libhector.a`.  You will need to link this file into your executable when you build your program.  If you have a place where you store all of your libraries (e.g., `/usr/local/lib`), you can copy it there, or you can just use it in place if you wish.  You will also need to be able to include the Hector header files in your code.  They are found in the 'headers' directory under the directory where you installed hector.  You could copy that entire directory tree to something like `/usr/include/hector` if you wish, but it's probably just as easy to leave it where it is.

You don't absolutely need any of the other files in the Hector directories, but a few others might be useful as examples.  The file `source/main-api.cpp` is an example of how to use the API to get data in and out of Hector.  You can build the example code by uncommenting these lines in the Makefile:
```
# hector-api: libhector.a main-api.o
# 	$(CXX) $(LDFLAGS) -o hector-api main-api.o -lhector -lgsl -lgslcblas -lm
```
Then run `make hector-api` to build the example.  From the top-level hector directory, run `hector-api input/api-example.ini` to run the example code.  The example code reads emissions for several gasses from the files in the `input/emissions` directory and loads those emissions into the Hector core through the API.  Emissions for the remaining gasses are set from the input file, as in the stand-alone version of Hector.

## Using the API

Hector classes are all contained in the `Hector::` namespace.  The classes needed to use the Hector API are:

* `Hector::Core`  This is the master controller that mediates all interactions between Hector components and with outside code.  
* `Hector::message_data`  Structure for sending data to Hector components
* `Hector::unitval`  Structure for representing a numerical value with attached units

### Initialization

### Setting Emissions

### Running the Model

### Retrieving Data

### Shutdown

## Building and Running Your Code

## Limitations and Caveats
