A page about the model's `unitval` system.

Steps to creating a  unitval variable within Hector.  

unitval - a very basic units system for numbers

Step One (X.hpp):
------------
 
* unitval X  

Step Two (X.cpp):
---------  
_In X::setData:_ 
unitval example:  

`if( varName == D_PREINDUSTRIAL_N2O ) {`
            `H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );`
            `N0 = unitval::parse_unitval( data.value_str, data.units_str, U_PPBV_N2O );`
   
_In X::getData:_  

unitval example:  

` if (  varName == D_PREINDUSTRIAL_X ) {`
            `H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );`
            `PX = unitval::parse_unitval( data.value_str, data.units_str, U_GG_X );`

If setting a new variable, see documentation for adding a new variable

_In X::run:_  
`X.set( x+y, U_GG_X );`
