How to add a new variable to a component.

add variable to ini file.  

add to hpp file
unitval X  

set within code:  
X = X.value( U_UNIT );  

add to set data:  
} else if( varName == D_MAX_HEAT_UPTAKE_EFF ) {
            H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );
            k_max.set( lexical_cast<double>( data.value_str ), U_W_M2_K );  
add to component data.hpp
#define D_MAX_HEAT_UPTAKE_EFF  "k_max"

