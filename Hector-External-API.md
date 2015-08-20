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

Hector classes are (with one exception) contained in the `Hector::` namespace.  The classes needed to use the Hector API are:

* `Hector::Core`  Master controller that mediates interactions between Hector components and with outside code.  
* `Hector::unitval`  Structure for representing a numerical value with attached units.  Values that you send to and receive from Hector will be packaged in this structure.
* `Hector::message_data`  Structure for holding messages for Hector components.  A message_data can hold a variety of different message types, but for messages from outside of Hector a message will be either a date (for retrieving data from a component), or a date paired with a `unitval` (for sending data to a component).
* `Hector::Logger`  Hector's logging class.  You only need to deal with this if you want to attach loggers to Hector components.
* `Hector::INIToCoreReader` Helper class used during initialization.  
* `Hector::CSVOutputStreamVisitor` Class that formats and writes Hector's output.  You will only need this if you want Hector to produce its native output.  If you are planning on retrieving data from Hector and using your code's output mechanism, you can skip it.
* `h_exception` Exception class.  If something goes wrong Hector will throw this class as an exception.

The Hector Core will be your interface for controlling and interacting with the simulation.  To run the simulation you use the Core's run method.  To get a component to do something you tell the Hector Core to send the component a message.  The type of the message determines what the component will do in response, and the contents of the message provide the input for whatever it is that the component will be doing.  The Core routes the message and returns the response, if any.  

A message comprises three parts:
* A **type** that indicates what you want the component to do.  The types you will encounter most frequently are *SETDATA* and *GETDATA*
* A **target** that indicates what the message is for.  Usually this will be the name of a gas or a type of forcing.  Valid targets have defined constants that are given in an [[appendix|Hector Message Targets]].
* The **contents** will provide the input for the component's action.  This will be a `message_data` object that you have packed with the relevant data.

### Initialization

The general procedure for initialization is:

1. Create an instance of `Hector::core`.
2. Initialize the core.
2. Read and parse the configuration (INI) file.
3. *(Optionally)* Attach an output stream visitor to Hector.
4. Set the core ready to run.  

All together, the procedure looks like this:

```C++
Hector::Core hcore;          // create the core
hcore.init();                // run init method

// create the INI reader:
Hector::INIToCoreReader coreParser(&hcore);
// use it to parse an input file:
coreParser.parse("input/myinput.ini");

/* This next part is OPTIONAL.  You only have to do it if you  want Hector's native output */
// set up an output file stream
std::ofstream ofile("output/my-hector-outputstream.csv");
// The output stream visitor formats and creates the output.  It needs
// the output stream we just created.
Hector::CSVOutputStreamVisitor hcosv(&ofile, true);
// Add the visitor to the core
hcore.addVisitor(&hcosv);
/* END of the OPTIONAL part */

hcore.prepareToRun();         // prepare Hector to run
```

### Setting Emissions

To set emissions for a gas, send a *SETDATA* message targeted at the gas you want to set emissions for.  You don't have to know which component handles the gas; the Core takes care of looking that up.  The message contents will be a date (the year you are setting emissions for) and a `unitval` (the emissions value).  Hector checks the units on the data passed in, but it doesn't convert on the fly.  [[Units for the gasses tracked by Hector|Hector Units]] are given in a separate appendix.

The entire process looks like this:
```C++
// emiss is a double with CO2 emissions in GtC/yr, presumably calculated elsewhere
// year is a double that gives the year
// hcore is an object of type Hector::Core
Hector::unitval data(emiss, U_PGC_YR);
Hector::message_data msg(year, data);
hcore.sendMessage(M_SETDATA, D_ANTHRO_EMISSIONS, msg);
```
You can ignore the return value from `sendMessage()` in this case, since the purpose of the message is to set data, not retrieve it.

### Running the Model

### Retrieving Data

### Shutdown

### Exceptions

## Building and Running Your Code

## Limitations and Caveats