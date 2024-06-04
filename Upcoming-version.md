### Work in progress 🚧 ###

Preparing the release of version 2.0! Although this new release introduces hardly any downward compatibility issues, it is a major upgrade because Linny-R will now also support *simulation of power flows through electricity grids*. This means that peculiarities of electrical power flow processes (in particular Kirchhoff's Voltage Law and quadratic transport losses) can be modeled with relatively little effort. Moreover, the composite constraints can now be defined to be dynamic: bound lines can be changed as a function of time, run, round, or virtually anything. 

Major feature enhancements:
* **Power grid modeling**
  * The *Model settings* dialog now features the option *Support power grid options*. When checked, a round orange button appears that will open the *Power grids* dialog. When one or more power grids have been defined, the *Process properties* dialog will feature a power grid drop-down menu. When a specific power grid is specified, the process will behave as a power grid element. Presently, these are assumed to be AC power lines, for which a length (in km) must be specified, which co-determines the reactance of the line, which determines the transport losses. Some later version may also support other types (transformers, DC cables). Note that power grid processes **must** have exactly 1 input link and 1 output link connecting them to regular products. Additionally, they can have links to data products, as these are not considered to be power flows.
  * Processes that represent power grid elements are identified by a colored strip at the bottom of the rectangle. When "collapsed" (i.e., displayed as a small rectangle) the relative load on a line (after the model has been solved) is visualized as a horizontal line across the white part of the rectangle. The thickness of this line is proportional with the square of the relative load (*level* / *upper bound*).
  * Power grid processes having upper bound = 0 (no transport capacity) are displayed as "crossed out". If they are part of a fundamental cycle, this cycle is considered to be broken and no Kirchoff Voltage Law constraint is added for this cycle.
  * Moving the cursor over a power grid process, more detailed process properties are displayed on the status line. When the *Shift* key is pressed and the *Documentation* dialog is visible, the power flows through the cycles of which the process is part are shown as a table. This permits checking whether Kirchhoff's Voltage Law is indeed observed.
  * When a model with power grids is solved, the *Monitor* dialog will display the cycle basis (block 1 only), and also the average losses per grid (for each block).
* **Dynamic composite constraints**
  * Until now, composite constraints were defined by drawing one or more bound lines using the constraint editor dialog. This is still the way to go, but now you can define the bound line point coordinates also dynamically. Select a bound line in the chart and then click on the *Add/modify bound line data* button (or double-click or Alt-click the bound line) and a new dialog appears that permits you to define bound line point coordinates in several ways:
    1. *Read data from an URL or a file:* The data should be separate lines (one per bound line) of semicolon-separated point coordinates (normalized, so values between 0 and 1). Per line, bound line data will be validated (and corrected if needed without warning). The (corrected) point coordinates will then appear as numbered items in a table.
    2. *Enter/edit data directly:* When you click on the _Edit_ button, you can enter point coordinate data lines directly, which will then be validated in the same way remote data is validated.
    3. *Define bound line point coordinates using an expression:* Using the Linny-R *grouping* operator <tt>;</tt>, you can specify a series of numeric values like so: <tt>0; 1/2; 2/5; 1; 1; 0.3</tt> which will be interpreted as (X, Y) point coordinates (0, 0), (0.4, 1), (1, 0.3). What makes this powerful is dat you can define a value using the complete expression syntax of Linny-R, including solver properties such as time step <tt>t</tt>.
  * In the lower part of the dialog you can add bound line selectors (similar to dataset modifier selectors) with associated expressions. When such an expression evaluates as a number, this number (with fractional part truncated) is interpreted as an index value N, meaning that the N<sup>th</sup> bound line in the table shown in the upper part of the dialog will be used. When the expression evaluates a a grouping, the grouped values will be interpreted as bound line point coordinates as explained under (c_ above. 

***WARNING:*** **Potential downward compatibility issues:**
* The function of bound line selectors has changed radically. Models that specified selectors for bound lines to ensure that these lines would be "active" only in certain runs will have to be revised: instead of using multiple bound lines each having specific selector(s), a single bound line should be defined with each line defined by point coordinate data, and selectors defining the specific data line index. 

New feature still "work in progress":
* When connected to internet, the horizontal toolbar features a TeX button that will toggle the viewer for mathematical formulas. The idea is that (in due time for *all* entities in the model) this window will show all equations that Linny-R generates for the entity being viewed (in the same way the *Documentation* dialog does this for comments associated with entities). The formulas are generated as LaTeX code that can be copied to the clipboard. They are rendered to mathematical formulas by KaTeX (a library that is dynamically loaded, hence the need for a live internet connection). 
* By default, decision variables and parameters such as bounds on processes and products are differentiated by generic subscripts (*p* for processes, *q* for products, *a* for actors, etc.). When the *Mathematical formulas* dialog is visible, the entity properties dialogs feature a light purple-shaded input field in the lower right corner that permits specifying the symbol (e.g., `A` for process A, or `\theta` for &theta;) that should be used as subscript instead of the generic subscript.

Minor modifications:
* Links that close a feedback loop in a process diagram are no longer displayed as dash-dotted arrows.
* Two-sided bound constraints *lb* <= X <= *ub* are now also used in CPLEX format files.

Bug fixes:
* Script no longer breaks when renaming a dataset modifier in the *Dataset manager*.
* When loading a model saved with some earlier version of Linny-R, the *Diagnose infeasible/unbounded problems* option is now checked by default.
* Equation names are now stored as URI-encoded strings to prevent invalid XML code.
* The *Chart manager* no longer rounds the y-values displayed for time step t in the lower right corner, so fractions < 1 are now shown.
* The *Format chart variable* dialog no longer permits line widths &le; 0, but now does permit scaling factors as small as 1e-6.
* Processes that have a *first commit* data link ("investment options") are now also visualized as "committed" (long-dash rim instead of dotted rim) when their initial level is specified as non-zero.
* Actor cash flow data products are now initialized with correct properties, and properties such as price, *sink*, *source*, *stock* and *integer* can no longer be changed.
* Actor cash flow data are now properly scaled back from solver results to actual currency units.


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
