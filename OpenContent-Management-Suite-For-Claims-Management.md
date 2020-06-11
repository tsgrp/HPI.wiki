OpenContent Management Suite Content Accelerator for Claims Management allows companies to extend their current data-driven claim systems with robust and efficient claims document management.

As an integrated solution, the Claims Management Accelerator does not require the replacement of existing data systems, only extensions to “electronic file enable” the claim systems saving a huge amount of rework for data processing and document processing if combined in a single effort. Data such as insured name, policy number and claim number can be passed to the solution when electronic file system is first accessed, saving critical data entry time, effort and reducing errors. 

The below integration point can be used from Guidewire, Duck Creek, Salesforce, or any custom system to allow for integration from these systems to create a claim and launch users directly into the claim folder. A typical integration involves generating a URL link on the existing interface that can be put into an iframe or launch a new tab/window that takes the user directly into the claim folder. It will commonly pass in some key metadata from the claims data system to populate and update the claim info each time it is launched.

![](https://github.com/tsgrp/HPI/blob/master/wiki-images/Cached-Repo%20-%20Insurance%20System%20Integration%20-%20Full.png)

## Integrations

### REST API
**Create/Update a Claim Folder and Navigate to the Claim**  
* **URL**  
`/claim`  
* **Method**  
`GET`  
* **Url Parameters**  
**Required:**  
`claimNumber=[claim number of folder to fetch/create/update]`  
**Optional:**  
Additional parameters can be passed. These parameter will be set on the claim folder if one exists, the matching parameters will be updated on the claim folder. All properties on the claim folder are valid parameters, below are two samples.  
`lossDate=[the Date of Loss]`  
`claimOwner=[the name of the claimant]`  
* **Data Parameters**  
None  
* **Success Response**  
    * **Code:** 200  
    * User will be routed to claim folder within the Content Accelerator  
* **Sample Call**  
Expected Result - claim folder created/updated for claim number 111111 and the user is routed to that folder. The claim folder has its attributes set to whatever values are passed in.

> https://domain.com/ocms/claim?claimNumber=8005882300&claimOwner=Joe%20Claimant&lossDate=2020-05-15&participants[]=Joe%20Claimant&participants[]=Slipping%20Jimmy&policyNumber=8675309


* All Fields Available
    * claimNumber
    * claimOwner
    * policyNumber
    * insuredName
    * participants[]  (Note, this is a repeating field, so must be passed in as an array, each time the key should be repeated)
    * lossDate
    * reportDate
    * closeDate

* Notes
    * Dates should be passed in in the following format: YYYY-MM-DD
    * Custom fields in your object model that extend the "claimDocument" can also be passed in. Example: customModel:myCustomAttribute would be passed in as `&myCustomAttribute=MyValue`