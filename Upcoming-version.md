## Work in progress 🚧 ##

Preparing the release of version 2.0! Although this new release should not introduce any downward compatibility issues, it is a major upgrade because Linny-R will now also support *simulation of power flows through electricity grids*. This means that peculiarities of electrical power flow processes (in particular Kirchhoff's Voltage Law and quadratic transport losses) can be modeled with relatively little effort.

### Feature enhancements ###

### Bug fixes ###

### How to upgrade the software on your computer ##
The official release via **Node.js** is planned for late April 2024, but you can add the new features to your current installation (version 1.9.3) by copying the following files from the `linny-r/code/static` directory here on Github to the corresponding directories in the `node_modules/linny-r/static` directory on your computer:
<pre>
  index.html
  linny-r.css
  images/
     eq-negated.png
     power.png
     tex.png
  scripts/
     (all files, as most of these scripts have been modified)
</pre>
### Ideas for future enhancements ###

* The _Chart Manager_ will permit setting a time step range for a chart. This limits the plotted time steps, thus reducing the chart width and permitting better formatting charts with a legend.  
Setting a time step range for a chart also affects what time series data is stored for experiments. This provides an easy way to leave out data on the beginning and end of the simulation period out of the analysis.  
* The _Experiment Manager_ will also facilitate more options for comparison across multiple variables, such as highlighting the Pareto-optimal runs (given a set of variables and a statistic) and highlighting clusters of runs that show similar outcomes (across a set of variables) with different colors.
