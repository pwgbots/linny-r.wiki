Summaries of new features and bug fixes for Linny-R versions released via [npm](https://www.npmjs.com/package/linny-r) can be found on the [ release pages](https://github.com/pwgbots/linny-r/releases). Documentation on earlier versions (up to 1.0.15) can be found on the Linny-R user information website: [https://linny-r.info](https://linny-r.info).

### Upcoming version 1.4.4 🚧 ###

Feature enhancements:
* The _Finder_ now features an _Edit attributes_ button that appears when all listed entities are of the same type, and not datasets or equations. Clicking this button will open the _Edit properties_ dialog for the first listed entity other than _(no actor)_ and _(top cluster)_. Attributes that have identical values for all listed entities are shown in blue, those having different values are shown in red. When OK is clicked, the attributes that have been modified are updated for **all** listed entities. Changing the entity name and/or actor name is prohibited to avoid name conflicts.
* The server script now also works with Inkscape 1.3.

Bug fix:
* After updating the properties of a node selected in the _Finder_, links from/to this node that should be invisible were drawn nonetheless. This has been resolved.
