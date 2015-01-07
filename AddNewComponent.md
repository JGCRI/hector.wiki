Here are the steps to create a new component (x):


Step one:
-------------------------------------

Add two new files:
      * /trunk/headers/core/xcomponent.hpp
      * /trunk/source/core/xcomponent.cpp

 \#include .hpp file in .cpp file

Step two:
-------------------------------------

Within X.cpp
 under Constructor
    Add all of the tseries variables that should allow for interpolation and their corresponding names
	
	XComponent::XComponent() {
	    X_emissions.allowInterp( true ); 
	    X_emissions.name = X_COMPONENT_NAME; 

under init
	inform the core what data the component can provide and what data the component depends on

	core->registerCapability( D_ATMOSPHERIC_X, getComponentName() );
	core->registerDependency( D_LIFETIME_X, getComponentName() ); 

under setData
	set the data that are used as inputs within this component, typically coming from the ini file.  See tseries.txt for examples of 	tseries versus unitvals in setData

under run
	the run method contains the equations used in this component.  Here is where you would want a log statement, written out to the 	component's log.

under getData
	these are data that the component can provide to another component, or the data that is being generated within the component.

----------------------------------------
Outside of the main .cpp and .hpp files
----------------------------------------

In avistor.hpp 
       Add class XComponent under the declarations of subclasses
       Add virtual void visit( XComponent*c ) {}

In core.cpp
	#include "components/xcomponent.hpp"
       Under init add:
		temp =  new XComponent();
       modelComponents[ temp-->getComponentName() ] = temp;

In component_names.hpp
	Under component names: #define X_COMPONENT_NAME “x”
	
In component_data.hpp
	define the variables within the component
	#define D_ATMOSPHERIC_X      "X"

In csv_outputstream_visitor.cpp
	#include 'components/xcomponent.hpp'
         
	void CSVOutputStreamVisitor::visit( XComponent* c ) {
   	if( !core->outputEnabled( c->getComponentName() ) && !in_spinup ) return;
	STREAM_MESSAGE_DATE( csvFile, c, D_X_COMPONENT, current_date );
	}

In csv_outputsream_visitor.hpp
	under public
	virtual void visit( XComponent* c);
