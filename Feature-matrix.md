## Introduction 
The following table details common HPI features and the level of support for Documentum, Alfresco, and Lucene/Solr.  Assuming this table is up to date, you can assume that big missing features are supported on both.  This way, we don't need to list *everything*.  For example, search works on all three.  Also, for brevity, this page is not going to list items that are not repository specific.  For example, in the admin you can choose whether or not to show the quick search.  Since that functionality is not repository specific, it's not included here.  For other features that interact with the repository, a certain action perhaps, please check with the HPI Product Manager.

Also, please note that this document should not be used as a Functional Requirements Spec (FRS).

## HPI Feature Matrix

### Search
Feature | Documentum | Alfresco | Lucene/Solr
--- | --- | --- | ---
Tableview | Yes | Yes | Yes
Gridview | Yes - thumbnails will not show until we integrate with thumbnail server | Yes | Yes, but no thumbnails
Listview | Yes - thumbnails will not show until we integrate with thumbnail server | Yes | Yes, but no thumbnails
Faceted Search | No - need to integrate with xPlore for facets | Yes | No, need to integrate with Lucene for facets
Cascading Attributes | Yes | Yes | No (scheduled for Q1 2014)


### HPI Actions
Feature | Documentum | Alfresco | Lucene/Solr
--- | --- | --- | ---
Acquire Workflow Task <sup>1</sup> | dctm | alf | portal
Add Documents <sup>2</sup>| dctm | alf | portal
Add Relationship | Worked only in HPI 2.0.  Has not been ported to 2.1+ | No | No
Add to Collection (Doc Viewer) | Yes | Yes | ???
Annotate | Yes | Yes | No
Bulk Upload <sup>2</sup>| Yes | Not Tested | Not Tested
template | dctm | alf | portal
template | dctm | alf | portal
template | dctm | alf | portal
template | dctm | alf | portal

Notes:
- <sup>1</sup> These tasks are Active Wizard specific.  Some of these could be generic in the future.  For example, the Complete Task action.  At some point, we may end up renaming wizard specific actions to have an 'AW' prefix.
- <sup>2</sup> The Add Documents action is deprecated.  We're moving towards using the Bulk Upload action exclusively, but cannot remove the add documents action until all features are ported over (ex: scanning integration)

View Properties | dctm | alf | portal
Bulk Import | dctm | alf | portal
Folder Notes | dctm | alf | portal
