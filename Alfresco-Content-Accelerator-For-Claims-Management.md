The Alfresco Content Accelerator for Claims Management allows companies to extend their current data-driven claim systems with robust and efficient claims management. Available for large or small insurance carriers and other claims management needs (Workers Compensation, Disability Claims, Rental Car Claims....), the solution provides for: 

* Allows for claims to be processed quicker for better customer retention. 
* Supports Modernization efforts for IT efficiency including movement to the cloud. 
* Allows for centralization of multiple systems into a digital claim file view for one source of truth 
* Through efficiency, allows for businesses to reduce their number of claims adjusters. 
* Enables faster and easier ways to share information between employees and third parties with advanced document manipulation, annotation and redaction capabilities. 

As an integrated solution, the Content Accelerator does not require the replacement of existing data systems, only extensions to “electronic file enable” the claim systems saving a huge amount of rework for data processing and document processing if combined in a single effort. Data such as insured name, policy number and claim number can be passed to the solution when electronic file system is first accessed, saving critical data entry time, effort and reducing errors. 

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