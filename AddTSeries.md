Steps to creating a tseries or unitval variable within Hector.  

tseries - the basic time series data type  
unitval - a very basic units system for numbers

Step One (x.hpp):
------------
 
* unitval X  
or   
* tseries<unitval> X  

Step Two (X.cpp):
---------  
_Under init or the conctructor:_  
	if a tseries, allow for interpolation  
	`X.allowInterp(true); ` 

_Under setData:_ 
unitval example:  

if( varName == D_PREINDUSTRIAL_N2O ) {
            H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );
            N0 = unitval::parse_unitval( data.value_str, data.units_str, U_PPBV_N2O );


tseries example:

if( varName == D_EMISSIONS_N2O ) {
            H_ASSERT( data.date != Core::undefinedIndex(), "date required" );
            N2O_emissions.set( data.date, unitval::parse_unitval( data.value_str, data.units_str, U_TG_N2O ) );
        
** note the difference in == (date not allowed) and != (date required) between the two

_Under getData:_  

unitval example:  

 if (  varName == D_PREINDUSTRIAL_O3 ) {
            H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );
            PO3 = unitval::parse_unitval( data.value_str, data.units_str, U_DU_O3 );

tseries example:  

if( varName == D_ATMOSPHERIC_N2O ) {
        H_ASSERT( date != Core::undefinedIndex(), "Date required for atmospheric N2O" );
        returnval = N2O.get( date );

If setting a new variable, see documentation for adding a new variable

_Under run:_  

set the variable (in this case N2O) to a tseries in this order - (runToDate, unitval)  
   `N2O.set( runToDate, unitval( previous_n2o + dN2O, U_PPBV_N2O ) );`  

in order to print to the log file:   
` H_LOG( logger, Logger::DEBUG ) << "Year " << runToDate << " N2O concentraion = " << N2O.get( runToDate ) << std::endl;`

or (for example, not within the code) if we are setting a variable to a unitval   
	`N2O.set( x+y, U_PPBV_N2O );`
