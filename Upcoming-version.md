### Work in progress 🚧 ###

Known bugs:
* _Chart Manager_ does not update when an entire table row is selected in the _Experiment Manager_.    
  Will be fixed in next release.   
  **Workaround:** Shift-click one cell on that row twice (so remove it and add it again to the selection).
* Runs result bar charts are flawed when results are negative numbers.  
  Will be fixed in next release. No workaround. 

### Ideas for future enhancements ###

* The _Chart Manager_ will permit setting a time step range for a chart. This limits the plotted time steps, thus reducing the chart width and permitting better formatting charts with a legend.  
Setting a time step range for a chart also affects what time series data is stored for experiments. This provides an easy way to leave out data on the beginning and end of the simulation period out of the analysis.  
* The _Experiment Manager_ will also facilitate more options for comparison across multiple variables, such as highlighting the Pareto-optimal runs (given a set of variables and a statistic) and highlighting clusters of runs that show similar outcomes (across a set of variables) with different colors.
