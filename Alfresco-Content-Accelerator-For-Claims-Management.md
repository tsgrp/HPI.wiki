The Alfresco Content Accelerator for Claims Management allows companies to extend their current data-driven claim systems with robust and efficient claims management. Available for large or small insurance carriers and other claims management needs (Workers Compensation, Disability Claims, Rental Car Claims....), the solution provides for: 

* Allows for claims to be processed quicker for better customer retention. 
* Supports Modernization efforts for IT efficiency including movement to the cloud. 
* Allows for centralization of multiple systems into a digital claim file view for one source of truth 
* Through efficiency, allows for businesses to reduce their number of claims adjusters. 
* Enables faster and easier ways to share information between employees and third parties with advanced document manipulation, annotation and redaction capabilities. 

As an integrated solution, the Content Accelerator does not require the replacement of existing data systems, only extensions to “electronic file enable” the claim systems saving a huge amount of rework for data processing and document processing if combined in a single effort. Data such as insured name, policy number and claim number can be passed to the solution when electronic file system is first accessed, saving critical data entry time, effort and reducing errors. 

## Integrations

### REST API
**Get or Create Claim Folder**  
* **URL**  
`/claim`  
* **Method**  
`GET`  
* **Url Parameters**  
**Required:**  
`claimNumber=[claim number of folder to fetch]`  
**Optional:**  
Additional parameters can be passed. These parameter will be set folder or if one exists, the matching parameters will be updated on the claim folder. All properties on the claim folder are valid parameters, below are two samples.  
`status=[the status of the claim]`  
`claimantName=[the name of the claimant]`  
* **Data Parameters**  
None  
* **Success Response**  
    * **Code:** 200  
    * User will be routed to claim folder within the Content Accelerator  
* **Sample Call**  
``` 
https://edge2.tsgrp.com/ocms/claim?claimNumber=111111   
https://edge2.tsgrp.com/ocms/claim?claimNumber=111111&status=Open&claimantName=Aaron Brown&policyNumber=999  
```
    * Expected Result - claim folder assigned to claim number 111111 is created and the user is routed to that folder. Upon sending the second request the claim now has a status of Open, claimant name is set to Aaron Brown and the policy number is 999.   