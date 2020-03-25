## Overview
This feature allows the user to perform an additional search inside view all documents. The purpose is to reduce the number of returned results to be under the "limit search results" configured limit; however, this feature can still be used when that limit has not been reached by the initial view all documents query. 

## Refined Search in View All Documents
### Configuration
To turn this feature on, go to Admin -> Stage -> (desired trac) -> Folder Actions -> View All Documents -> scroll down to additional configurations -> switch on Enable Additional Searching.
Once active, this feature uses the view all documents search configuration and the configured query type. This feature allows the user to select one document object type to perform the refined search on. The object types available are selected from the search config's attribute search. The displayed form for each object type can be set in the attribute search config. **Additional Searching is not supported for the getChildren query type and does not support searching on folder object types**

### Refined Search in Action
#### Performing a Search
Navigate to any folder that belongs to the configured trac. Find the search icon button near the right of the search result controls bar. Clicking on this button opens a slide out pane. At the top is a drop down where you can select which document type you would like to search against. The form below matches the what is configured for that object type. Populating any of the form values will return results matching that criteria. To search, click the search button at the top. To empty out the current form, click the reset button located next to the search button.
#### Handling the Refined Search Results
After searching, the pane will slide out. The displayed results are those of the additional search. Notice the search button is now displayed as active and text appears to the right of the search results message. All text and facet filtering and as well as pagination functionality is still active for the user to use. Clicking on the search icon again will allow you to perform a new search independent of the previous search. Clicking on the reset search message runs the initial view all documents search before any additional searching was performed. 