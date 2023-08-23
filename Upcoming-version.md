### Upcoming version 1.5.0 🚧 ###

Feature enhancements:
* To facilitate plotting of load curves for assets, the _Chart Manager_ now permits sorting variables so that their values are plotted in descending or ascending order. This does not change the series data; the time step sequence is re-ordered only when plotting a line.  
When multiple variables are sorted in a chart, each will be plotted with its own transformed time step sequence.  
When sorting a variable "alone", the other variables in chart are plotted on the untransformed time step sequence.  
When sorting a variable as "leader", **all** variables in the chart are plotted on the transformed time step sequence.  
When multiple variables are sorted as "leader", the time scale is transformed on the multi-level sort of these variables, where the plotting order of the variables in the chart determines the first comparison level, second comparison level, etc.
* The _Chart Manager_ now also permits setting a time step range for a chart. This limits the plotted time steps, thus reducing the chart width and permitting better formatting charts with a legend.  
Setting a time step range for a chart also affects what time series data is stored for experiments. This provides an easy way to leave out data on the beginning and end of the simulation period out of the analysis.  

### Ideas for future versions ###

* Facilitate plotting data across experiment runs. This option will be provided by the _Experiment Manager_ when in "view results" mode. Then the statistic (typically &mu;) can be selected as usual, but now the run numbers (optionally labeled with their selectors) will be used as x-axis.
* Permit actor cash flows (CI, CO and CF) to be added to a diagram as special data products (with unique names like $CF: _actor name_) that can only have outgoing data links (so only to data products), but otherwise behave like regular products. This makes it possible to specify lower and/or upper bounds on the cash flow of actors, or define more sophisticated constraints by summing (weighted) cash flows for several actors in an additional data product, and setting bounds on this data product.
