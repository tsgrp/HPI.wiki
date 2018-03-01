# Overview
Search Results View is a core HPI module that is used in Search, View All Documents, and Collections. Below is a check list of testing scenarios a developer should go through if touching any of these files:
* tableview.js
* searchresults.js
* searchresultscontrols.js
* viewalldocuments.js
* facetsearch.js
* thumbnailview.js
* ANY Slick Grid files

# List of Scenarios
## Collections
* Sorting
* Filtering based on text
* Clearing the text filter
* Right clicking pops up a context menu
  * Currently Broken in Trunk
* Results Per Page
* Pagination
  * Make sure to test all cases with multiple pages
* Does check all and uncheck all work
  * Currently Broken in Trunk when on the last page
* Does the SearchControlResults properly display the number of results available
  * With text filtering?
* Can you alter what is shown in the table correctly? (Choosing columns to display, force fit, Reorder the columns, etc)
  * Adding too many columns causes the values in certain rows to become blank (issue already)
* Does resizing the window properly adjust the table
* Can you select all or multiple rows and the indicator updates to the number of docs selected?

## Search (Thumbnail view and Tableview)
* Does Sorting work?
* Does sorting persist when switching from thumbnail view to table view?
* Does Right clicking cause a context menu to popup?
  * Does it correctly bring up group actions vs single doc actions
* Does the actions drop down disappear when no docs are selected?
  * Show single doc actions when one doc is selected?
  * Show group actions when multiple docs are selected?
* Does Results Per Page work?
  * Does it persist when switching between thumbnail view and tableview?
* Does pagination work correctly?
  * Make sure to test all cases with multiple pages
  * Does it persist between thumbnail view and tableview?
    * It does from tableview to thumbnail view but not from thumbnail view to tableview, (issue already)
* Does check all and uncheck all work?
  * Currently Broken in Trunk when on the last page
* Does the SearchControlResults properly display the number of results available?
  * With text filtering?
  * With facet filtering?
  * With predefined views?
    * Predefined views do not properly work in trunk, unless those docs that will be filtered are currently their. Seems to break when not on the first page of the search
  * With any combo of the above scenarios?
* Do filters persist between tableview and thumbnail view?
  * Text filtering?
    * Works going from thumbnail view to tableview but not from tableview to thumbnail view (issue already)
  * Facet filtering?
  * Predefined Views?
* Can you alter what is shown in the table correctly? (Choosing columns to display, force fit, Reorder the columns, etc)
  * Adding too many columns causes the values in certain rows to become blank (issue already)
  * Making the window small with force fit on and then turning it off and making the window big again causes weird pagination issues
* Does resizing the window properly adjust the table?
* Can you select all or multiple rows and the indicator updates to the number of docs selected?
* When resetting table view do the following go back to their defaults?
  * Filtering?
  * Results Per Page?
    * Broken in trunk
  * Pagination?
  * Visible columns and their orders?
* Does Save and re-populate last filter used work?
  * Going from one search to another?
    * Does filter but does not properly update the filter input box with the filter text
  * Going from search to stage and back?

## Standard Table View in Search
* When going from tableview or thumbnail view, does the Standardize table set the results per page to the defaulted config option?
  * When going back to tableview or thumbnail view, does the results per page update to what was there before going into standardized table?
* Nothing should persist from the other views
    * Sorting
    * Filtering
    * Results per page
    * Facets
    * Columns
    * Pagination
* Does Right clicking popup a context menu?
  * Does it correctly bring up group actions vs single doc actions?
* Does the actions drop down disappear when no docs are selected?
  * Show single doc actions when one doc is selected?
  * Show group actions when multiple docs are selected?
* Does check all and uncheck all work?
  * Currently Broken in Trunk when on the last page
* When returning to tableview or thumbnail view from standardized table, no predefined views should be reapplied. 
* You should not be able to see the following
  * Facets
  * Predefined Views
  * Text Filter
  * Results Per page
    * Broken in Trunk

## Standard Table View in VAD
* When going from tableview or thumbnail view, does the Standardize table set the results per page to the defaulted config option?
  * When going back to tableview or thumbnail view, does the results per page update to what was there before going into standardized table?
* Nothing should persist from the other views
    * Sorting
    * Filtering
    * Results per page
    * Facets
    * Columns
    * Pagination
* Does Right clicking popup a context menu?
  * Does it correctly bring up group actions vs single doc actions?
* Does the actions drop down disappear when no docs are selected?
  * Show single doc actions when one doc is selected?
  * Show group actions when multiple docs are selected?
* Does check all and uncheck all work?
  * Currently Broken in Trunk when on the last page
* When returning to tableview or thumbnail view from std view, predefined view from userPreferences SHOULD be reapplied. 
* You should not be able to see the following
  * Facets
  * Predefined Views
  * Text Filter
  * Results Per page

## View All Documents
* Does sorting persist when switching from thumbnail view to table view?
* Does right clicking cause a context menu to popup?
  * Does it correctly bring up group actions vs single doc actions?
* Does the actions drop down disappear when no docs are selected?
  * Show single doc actions when one doc is selected?
  * Show group actions when multiple docs are selected?
* Does Results Per Page work?
  * Does it persist when switching between thumbnail view and tableview?
* Does pagination work correctly?
  * Make sure to test all cases with multiple pages
  * Does it persist between thumbnail view and tableview?
    * It does from tableview to thumbnail view but not from thumbnail view to tableview, (issue already)
* Does check all and uncheck all work?
  * Currently Broken in Trunk when on the last page
* Does the SearchControlResults properly display the number of results available?
  * With text filtering?
  * With facet filtering?
  * With predefined views?
    * Predefined views do not properly work in trunk, unless those docs that will be filtered are currently their. Seems to break when not on the first page of the search
  * With any combo of the above scenarios?
* Do filters persist between tableview and thumbnail view?
  * Text filtering
    * Works going from thumbnail view to tableview but not from tableview to thumbnail view (issue already)
  * Facet filtering
  * Predefined Views
* Can you alter what is shown in the table correctly? (Choosing columns to display, force fit, Reorder the columns, etc)
  * Adding too many columns causes the values in certain rows to become blank (issue already)
  * Making the window small with force fit on and then turning it off and making the window big again causes weird pagination issues
* Does resizing the window properly adjust the table?
* Can you select all or multiple rows and the indicator updates to the number of docs selected?
*When resetting table view do the following go back to their defaults?
  * Filtering
  * Results Per Page
    * Broken in trunk
  * Pagination
  * Visible columns and their orders
    * Broken in trunk
* Does Save and re-populate last filter used work?
  * Going from one search to another?
    * Does filter but does not properly update the filter input box with the filter text
  * Going from search to stage and back?

## Actions
Do the following actions work as expected in Collections, Search, and View All Documents?
* Delete Document
  * When deleting a document, does the view update to to remove that document?
    * Not in thumbnail view for VAD or Search
  * Does the search results message update to the correct number of documents
    * Currently not working in any scenario
* Soft Delete
* Bulk Properties
* Download As Zip
* Export Folder
* Export Forms
