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
_In X::init or X::conctructor:_  
	if a tseries, allow for interpolation  
	`X.allowInterp(true); ` 

_In X::setData:_ 
unitval example:  

`if( varName == D_PREINDUSTRIAL_N2O ) {`
            `H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );`
            `N0 = unitval::parse_unitval( data.value_str, data.units_str, U_PPBV_N2O );`


tseries example:

`if( varName == D_EMISSIONS_N2O ) {`
            `H_ASSERT( data.date != Core::undefinedIndex(), "date required" );`
            `N2O_emissions.set( data.date, unitval::parse_unitval( data.value_str, data.units_str, U_TG_N2O ) );`
        
** note the difference in == (date not allowed) and != (date required) between the two

_In X::getData:_  

unitval example:  

` if (  varName == D_PREINDUSTRIAL_X ) {`
            `H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );`
            `PX = unitval::parse_unitval( data.value_str, data.units_str, U_GG_X );`

tseries example:  

`if( varName == D_ATMOSPHERIC_X ) {`
        `H_ASSERT( date != Core::undefinedIndex(), "Date required for atmospheric X" );`
        `returnval = X.get( date );`

If setting a new variable, see documentation for adding a new variable

_In X::run:_  

set the variable to a tseries in this order - (runToDate, unitval)  
   `X.set( runToDate, unitval( previous_x + dx, U_GG_X ) );`  

in order to print to the log file:   
` H_LOG( logger, Logger::DEBUG ) << "Year " << runToDate << " X concentraion = " << X.get( runToDate ) << std::endl;`

or if we are setting a variable to a unitval   
	`X.set( x+y, U_GG_X );`
