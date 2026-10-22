# Contributing to the package
* Create a branch within this repo and make updates in your branch.
* Function names should be camelCase and use the "verbNoun" format, e.g., stackPlantPresence
* Arguments for functions should also use camelCase.
* Default data inputs are assumed to be a list object from the neonUtilities package, unless otherwise noted in the function documentation.
* When your updates are ready for review, submit your pull request to the dev branch.

# Code development guidelines
* Functions should accept lists as input as downloaded from neonUtilities::loadByProduct() as well as individual tables as separate input arguments if a list is not provided by the user.
* Use inputDataList as default list input argument name.
* Use input[TableName] as table input argument names - e.g., 'inputCore' for 'bbc_percore' table input to root functions.
* Implement error handling to provide useful feedback to end-users when both lists and tables are supplied, when lists that lack required tables are supplied, when tables are supplied that lack required columns, when tables lack data (either provided within a list or separately), etc.
* Implement testing using testthat to verify, at minimum, that:
  - Using test dataset, output data are expected type and dimensions. 
  - Can also evaluate whether specific anticipated values are returned after processing test dataset, if appropriate.
  - All errors are generated as expected - e.g., list and table input error handling.

## Additional best practices:
* Avoid using hyphens in any new column names that are created, as these require special handling via `` characters and are needlessly difficult for end-users.
* Column names with units or data that are already defined in the NEON "Variables" file that comes with neonUtilities downloads should be re-used whenever possible.
* Columns with new derived data/units should have names that include the units, separated via an "_". Example: dryMass_Mgha.
* Any function producing biomass as an output should include a column with units "Mg per hectare" with separate plot- and site-level table outputs. This will enable the biomass umbrella function that is envisioned to easily incorporate results.
* The site-level output table should have mean, sd, and plotNum columns - e.g., 'rootMassMean_Mgha', 'rootMassSD_Mgha', 'rootPlotNum'.