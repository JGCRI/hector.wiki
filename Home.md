**NOTE**: This wiki is **outdated** and will soon be removed (see [#344](https://github.com/JGCRI/hector/issues/344) and [#280](https://github.com/JGCRI/hector/issues/280)).
The updated Hector manual can be found at https://jgcri.github.io/hector/articles/manual.

Welcome to the Hector Wiki!
============================

Science
--------------------
* Simple climate models play an integral role in policy and scientific communities. They are used for climate mitigation scenarios within integrated assessment models, complex climate model emulation, and uncertainty analyses.
* Hector has three main carbon pools: an [atmosphere](Atmosphere), land, and ocean. The model's [terrestrial](Terrestrial) carbon cycle includes respiration and primary production, accommodating arbitrary geographic divisions into, e.g., ecological biomes or political units.
* Hector actively solves the inorganic carbon system in the surface [ocean](Ocean), directly calculating air–sea fluxes of carbon and ocean pH. Hector reproduces the global historical trends of atmospheric [CO2] and surface temperatures.

Model philosophy
--------------------
* Complexity only where warranted.
* Open source: all code freely available.
* Clean, modern, object-oriented code.
* Flexible: model components, outputs, inputs can be changed.
* Fast.

Building and running Hector
--------------------
* How to [[build Hector from source|BuildHector]].
* What [input files](InputFiles) the model requires, and what [output files](OutputFiles) it produces.
* About Hector's [version numbering](VersionNumbers).
* How to use the model [backend](Backend) written in [R](http://cran.r-project.org).
* Running Hector subject to [constraints](Constraints).

Programming topics
--------------------
* Learn how to create a new [component](AddNewComponent) or [variable](AddNewVariable) in Hector.
* Hector internals: [unitvals](Unitvals), [time series](TimeSeries), data passing, the component API.
* The Hector [style guide](StyleGuide).
* Read the documentation for the [[Hector External API]] to learn how to link Hector to another model.

Publications
--------------------
* Manuscript describing the initial version of Hector is [online](http://www.geosci-model-dev.net/8/939/2015/gmd-8-939-2015.html).
* Manuscript describing the ocean component of Hector is [online] (http://www.biogeosciences.net/13/4329/2016/).
