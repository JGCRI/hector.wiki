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
