# Welcome to the Linny-R wiki! #

This wiki will be used to document **the source code** of Linny-r.

Summaries of new features and bug fixes for Linny-R versions released via [npm](https://www.npmjs.com/package/linny-r) can be found on the [release pages](https://github.com/pwgbots/linny-r/releases). Documentation on earlier versions (up to 1.0.15) can be found on the Linny-R user information website: [https://linny-r.info](https://linny-r.info).

### Upcoming version 1.4.4 🚧 ###

Feature enhancements:
* The _Finder_ now features an _Edit attributes_ button that appears when all listed entities are of the same type, and not datasets or equations. Clicking this button will open the _Edit properties_ dialog for the first listed entity other than _(no actor)_ and _(top cluster)_. Attributes that have identical values for all listed entities are shown in blue, those having different values are shown in red. The attributes that have been modified are highlighted with more emphasis, and when OK is clicked, only these attributes are updated for **all** listed entities. Changing the entity name and/or actor name is prohibited to avoid name conflicts.
* The server script now also works with Inkscape 1.3.

Bug fixes:
* After updating the properties of a node selected in the _Finder_, links from/to this node that should be invisible were drawn nonetheless. This has been resolved.
* Constraint arrows are now drawn correctly when a process on either end is collapsed.
* Constraint arrows are now redrawn when a node is resized.

The reference guide for the graphical language and the user guide for the browser-based editor are developed on https://linny-r.info.

> **Note**
> This wiki is still in its infancy, but likely to comprise the following parts:

* [[Linny-R architecture]]
* [[Directory structure]]
* Scripts
   * Model
   * Controller
   * GUI (Graphical User Interface)
   * Server
   * Console
* [[HTML]]
* [[CSS]]
* [[package.json]]
