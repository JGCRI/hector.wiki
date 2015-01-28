Reproducing the figures using R found with the Hartin et al., (2015) GMD study.  

First
-------
We need 3 files that do not change:
op.R, op_parser.R, and op_grapher.R  

Second
----------
Make an experiment specific script that will process all of the Hector, CMIP5, and MAGICC data and save in a csv file.

# SPECIFY FILES AND SCENARIOS
INFILES <- c("outputstream_rcp26.csv","outputstream_rcp45.csv","outputstream_rcp60.csv", "outputstream_rcp85.csv")

SCENARIOS <-c("rcp26","rcp45","rcp60", "rcp85")
COMPARISON_DATA <- "C:/Users/hart428/Documents/GitHub/hector/output/comparison_data/GMD_2014/"

# CALL OP.R TO READ IN MODEL RESULTS AND SUPPLEMENTARY DATA
source( "/hector/output/op.R" )	 # read in data, etc.  

#save d in a large csv to be used in figures.R  
write.table(d, file="hector_data.csv", row.names=F)



