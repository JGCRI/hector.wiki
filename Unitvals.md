Hector both *allows* (internally to each component, and when reading inputs) and *requires* (passing data between components, and writing outputs) values to have associated **units**. The internal unit system is simple, not providing [unit conversion](http://www.boost.org/doc/libs/1_57_0/doc/html/boost_units.html) for example, but also lightweight and easy. Our use of units is prompted primarily by safety–to avoid the "Mars Surveyor" problem of mismatched unit–as well as having easy-to-interpret outputs.

The internal C++ type is called `unitval`, with relevant code all located in `headers/data/unitval.hpp`.

Creating a variable with associated unit
--------------

unitval x;


Doing math
--------------
```
unitval x = y + z;  # y and z must have same units
```

Extracting a `unitval` value
--------------
double x = y.value(U_PGC);  # we have to provide y's units correctly to get value

When is `unitval` required?
--------------
Using `unitvals` within a component is optional, but they're required when passing data between components. This falls into three categories:

* Querying the core for data.
* Responding to a query for data.
* Output.

When is `unitval` optional?
--------------
In input files.

```
if( varName == D_PREINDUSTRIAL_N2O ) {`
            `H_ASSERT( data.date == Core::undefinedIndex() , "date not allowed" );`
            `N0 = unitval::parse_unitval( data.value_str, data.units_str, U_PPBV_N2O );`
```
