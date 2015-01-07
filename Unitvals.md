Hector both allows (internally to each component, and inputs) and requires (passing data between components, and outputs) values to have *units*. The internal unit system is simple, not providing [preprocessor unit conversion](http://www.boost.org/doc/libs/1_57_0/doc/html/boost_units.html) for example, but also lightweight and easy. Our use of units is prompted primarily by safety–to avoid the "Mars Surveyor" problem of mismatched unit–as well as having easy-to-interpret outputs. 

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