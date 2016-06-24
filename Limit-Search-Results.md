In the HPI Admin's search configuration, it's possible for the administrator to define a search results limit.  Based on the underlying repository, however, there are some items to keep in mind:

## Alfresco
Alfresco will alsways only return 2,000 results for a single search query.  Therefore, if you set a search results limit in HPI, you must use a value less than 2,000.

## Documentum
When querying Documentum with a `RETURN_TOP(X)` hint in the query, the content server will process the "top" values in a row based manner.  This means that unexpected results can come back when querying on repeating attributes.  To fix this issue, you must execute the following steps:

1. On the content server, edit the `${DOCUMENTUM}/dba/config/${repository.name}/server.ini` file
1. Set the following value: `return_top_results_row_based=false`
1. Restart the docbase and content server