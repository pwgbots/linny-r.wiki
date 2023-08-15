Summaries of new features and bug fixes for Linny-R versions released via [npm](https://www.npmjs.com/package/linny-r) can be found on the [ release pages](https://github.com/pwgbots/linny-r/releases). Documentation on earlier versions (up to 1.0.15) can be found on the Linny-R user information website: [https://linny-r.info](https://linny-r.info).

### Upcoming version 1.4.3 🚧 ###

Feature enhancements:
* The _Finder_ now features an _Edit attributes_ button that appears when all listed entities are of the same type, and not datasets or equations. Clicking this button will open the _Edit properties_ dialog for the first listed entity other than _(no actor)_ and _(top cluster)_. Attributes that have identical values for all listed entities are shown in blue, those having different values are shown in red. When OK is clicked, the attributes that have been modified are updated for **all** listed entities. If the entity name and/or actor name has been modified, the changes will be applied "smartly" (i.e., by taking into consideration tail numbers and prefixes) to avoid name conflicts.

Bug fixes:
* The _Copy entity attributes to clipboard_ button of the _Finder_ now works as intended.
* When Alt- or double-clicking a dataset with a prefixed name in the _Finder_, its prefixes are expanded in the _Dataset Manager_.
