The TSG Compliance Solution is comprised of a number of TSG products: OpenContent Management Suite, OpenAnnotate and OpenOverlay.

## Business Scenario
The compliance solution is geared towards applications with the following very high level requirements:

* Documents are tightly controlled, both in security and versioning
* A Change Request process is required to make document modifications

### Document Versioning and Security
In the TSG Compliance solution, security and versioning are tightly controlled.  At a high level:

#### Document Status and Versions
* All documents start out as 0.1 and have a status of `Draft`.  All subsequent revisions are the next minor version.  Checking in the document  as a major version or the same version is disallowed.
* When the document is routed for review, it is promoted to an `In Review`.
* When the document is routed for approval, it is promoted to an `Pending Approval` status.
* When the document is approved, it is promoted to the `Approved` status and promoted to the next major version (ex: 1.0).  Approved documents are given an effective date
* On the effective date, the `1.0, Approved` document is promoted to `Effective`.
* When the 1.0, Effective document is modified, the subsequent version is `1.1, Draft`.
* When 1.x successfully completes the approval route, it becomes `2.0, Approved`.
* Upon 2.0's effective date, 2.0 is promoted to the `Effective` status. 1.0 is promoted to the `Superseded` status.
* `2.0, Effective` can be promoted to the `Obsolete` status if it becomes obsolete at some point in the future.

#### Document Status and Security
Note - clients can setup repository security for controlled documents in any way necessary to support business requirements.  The items below represent typical security scenarios from our clients.

* `Draft`, `In Review`, and `Pending Approval` documents are only viewable and editable by certain group(s) of users.  In most implementations, documents are not editable in the Pending Approval state.
* `Approved` and `Effective` documents are:
  * viewable by all users in the system
  * editable by certain group(s) of users
* `Superseded` and `Obsolete` documents are:
  * viewable by certain group(s) of users
  * not editable by any users

### TSG Compliance Solution - ECM Platform Differences
The TSG Compliance Solution achieves the above requirements differently based on the abilities of each ECM platform.

#### Documentum
* The `CURRENT` version label is tied to the latest 0.x version.  After 1.0 is created, the `CURRENT` version label is only ever applied on major versions.
* The `LATEST` version label is always applied to the highest version number
* ACLs are applied appropriately to versions as the document status changes.  For example, the `1.0, Effective, CURRENT` version has a different ACL vs. the `1.1, Draft, LATEST` version.
* Search defaults to only searching on `CURRENT` versions.  A slider in HPI allows document editors to search across all versions.  Most users do not have the ability to see non-CURRENT versions, which is why the search defaults to `CURRENT`.

#### Alfresco
* Security is applied via aspects.  For example, when a document is made `Effective`, it gets the `tsg:effective` aspect.  This aspect sets the status and security appropriately.
* Alfresco **does not** allow:
  * Aifferent security to be applied to different versions of an object.
  * A single search to run across the SpacesStore and VersionStore

Because of Alfresco's limitations around security and versions, TSG introduced a "Chain Versionable" module that allows Alfresco to function properly for controlled document scenarios.  Check out [this blog post](http://www.tsgrp.com/2017/08/14/alfresco-versioning-how-to-make-it-better-with-the-tsg-chain-version-module/) for more information on the Chain Versionable module.


##### Legacy Alfresco
Prior to implementing Chain Versionable in August 2017, the following describes how we handled the controlled document scenario in Alfresco:

* When `1.0, Effective` is checked in, a new object is created in Alfresco for the `1.1, Draft`.  This means that the 1.0 and 1.1 versions are actually separate object nodes in Alfresco.  A `tsg:supersedes` association is created to maintain the relationship between the nodes.
* When the 1.x version is promoted to `2.0, Effective`, the 1.0 version has the `tsg:effective` aspect removed and the `tsg:superseded` aspect is applied.  This causes the document to become `1.0, Superseded`.
* Since Alfresco does not allow two documents to live in the same folder with the same name, Controlled Documents automatically have the version number appended to the object name.  So a document with the object name `TSG-101`, will actually have the name attribute set to `TSG-101-0.1`.  Once the document is approved, it will be `TSG-101-1.0`.  If this approved document is minor versioned, there will be a new node created in the same folder named `TSG-101-1.1`.
* Because of the security limitation above:
  * All searches are across all "versions" of a controlled document.  For example, if a Document Editor searches for Document Number 'TSG-101', the search will return the `1.0, Effective` document as well as the `1.1, Draft` document, which are separate nodes in the repository.  If a Consumer executes the same search, only the `1.0, Effective` node will be returned.