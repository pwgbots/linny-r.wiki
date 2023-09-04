### Work in progress 🚧 ###

Known bugs:
* _Chart Manager_ script breaks when in "view experiment run results as bar chart" mode and "blank" runs are selected (runs that have not been executed and for which hence no data is available yet). After error, chart manager does not respond well. Re-loading the page (i.e., refresh Linny-R in browser) and then reloading the model is necessary.   
  Bug fixed; code file updated on 04/09/2023 21:57; will be published in next release.    
  Workaround: do not click on row title of results table in _Experiment Manager_. 

### Ideas for future enhancements ###

* The _Chart Manager_ will permit setting a time step range for a chart. This limits the plotted time steps, thus reducing the chart width and permitting better formatting charts with a legend.  
Setting a time step range for a chart also affects what time series data is stored for experiments. This provides an easy way to leave out data on the beginning and end of the simulation period out of the analysis.  
* The _Experiment Manager_ will also facilitate more options for comparison across multiple variables, such as highlighting the Pareto-optimal runs (given a set of variables and a statistic) and highlighting clusters of runs that show similar outcomes (across a set of variables) with different colors.
