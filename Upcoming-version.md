### Upcoming version 1.4.4 🚧 ###

Feature enhancements:
* The _Finder_ now features an _Edit attributes_ button that appears when all listed entities are of the same type, and not datasets or equations. Clicking this button will open the _Edit properties_ dialog for the selected entity, or for the first listed entity other than _(no actor)_ and _(top cluster)_. The input fields for attributes that have identical values for all listed entities are shown in blue; the input fields for attributes having different values are shown in red. The attributes that have been modified are highlighted with more emphasis, and when OK is clicked, only these attributes are updated for **all** listed entities. Changing the entity name and/or actor name is prohibited to avoid name conflicts.
* The server script now also works with Inkscape 1.3.

Bug fixes:
* After updating the properties of a node selected in the _Finder_, links from/to this node that should be invisible were drawn nonetheless. This has been resolved.
* Constraint arrows are now drawn correctly when a process on either end is collapsed.
* Constraint arrows are now redrawn when a node is resized.

### Ideas for more enhancements ###

* Future version (1.5?) will permit sorting variables in charts. This will not change the series data, but reorder the time step sequence. 
When multiple variables are sorted in a chart, each will be plotted on its own transformed time scale.  
When sorting a variable "alone", the other variables in chart are plotted on the untransformed time scale.  
When sorting a variable "leading", all variables in the chart are plotted on the transformed time scale.  
When multiple variables are sorted "leading", the time scale is transformed on the multi-level sort of these variables, where the plotting order determines first basis for comparison, second basis for comparison, etc.
* Future version will also permit setting a time step range for a chart. This will limit the plotted time steps, thus reducing the chart width and permitting better formatting charts with a legend.  
Note that this will also affect what time series data is stored for experiments. This provides an easy way to leave out data on the beginning and end of the simulation period out of the analysis.  
* Future version will also facilitate plotting data across experiment runs. This option will be provided by the _Experiment Manager_ when in "view results" mode. Then the statistic (typically &mu;) can be selected as usual, but now the run numbers (optionally labeled with their selectors) will be used as x-axis.
