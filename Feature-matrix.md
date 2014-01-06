## Introduction 
The following table details common HPI features and the level of support for Documentum, Alfresco, and Lucene/Solr.  Assuming this table is up to date, you can assume that big missing features are supported on both.  This way, we don't need to list *everything*.  For example, search works on all three.  For smaller items, a certain action perhaps, please check with the HPI Product Manager.

Also, please note that this document should not be used as a Functional Requirements Spec (FRS).

## HPI Feature Matrix

### Search
Feature | Documentum | Alfresco | Lucene/Solr
--- | --- | --- | ---
Tableview | Yes | Yes | Yes
Gridview | Yes - thumbnails will not show until we integrate with thumbnail server | Yes | Yes, but no thumbnails
Listview | Yes - thumbnails will not show until we integrate with thumbnail server | Yes | Yes, but no thumbnails
Faceted Search | No - need to integrate with xPlore for facets | Yes | No, need to integrate with Lucene for facets

template | dctm | alf | portal

### Stage
