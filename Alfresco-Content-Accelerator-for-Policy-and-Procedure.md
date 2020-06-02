* How to define a custom object type as a Quality Document
* How to customize lifecycles
  * Enable custom types
  * Update lifecycle state names
  * Microservices?
* How to enable TBR on a custom object type
* How to update security
* 

---------------------------------
---------------------------------

#These types will have previous minor versions superseded upon "Approval" (list types in "OCName" format)
#Otherwise, documents will supersede on "Effective"
wizard.lifecycle.docTypes.supersedeOnApproval=

# Wizard module default property values.
# DO NOT change this file unless you are adding new properties that need a default value. 
# Use the project-placeholders.properties file for project specific changes that must be made.
# Use the override-placeholders.properties file for environment specific changes that must be made.
#
# Blank values here should be overridden by concrete impls (ex: wizard-dctm-defaults.properties).

#AW Groups
wizard.group.admins=wizard_administrators
wizard.group.contributors=wizard_contributors

#Repository Paths
wizard.path.admin=/Wizard/admin
wizard.path.approval.details=/Wizard/docApprovalDetails
wizard.path.autonumber=/Wizard/autonumber
wizard.path.production=/Wizard/production
wizard.path.query=/Wizard/query
wizard.path.workflow=/Wizard/workflow

#Relationship Names
wizard.rel.activities=aw_rel_page_set_activities
wizard.rel.role=aw_rel_page_set_role
wizard.rel.supporting.doc=aw_rel_supporting_document
wizard.rel.wf.doc=aw_rel_workflow_document
wizard.rel.wf.definition=aw_rel_workflow_definition
wizard.rel.origin.folder="aw_rel_origin_folder"

#Approval details relationship names.  For some ECM systems, there are two, others one.  Assume one.
wizard.rel.approval.details.form=aw_rel_approval_details
wizard.rel.approval.details.controlleddoc=aw_rel_approval_details

#Approval Details types
wizard.approval.details.doc.type.form=
wizard.approval.details.doc.type.controlleddoc=

wizard.esigs.maintainSignatures=false

#Should microstates be enabled?
wizard.microstates.enabled=true

#Flag to determine whether emails will be sent to the initiator (true) or the form owner (false).
wizard.workflow.email.sendToInitiator=true

#Lifecycle Configurations
wizard.promote.to.state.on.approved=approved

#AW Controlled Doc Auditing Properties
doc.audit.obsolete.event=Obsolete Document
doc.audit.obsolete.description=Obsolete Document
doc.audit.obsolete.extras.reason=Reason for Obsoletion

#Audit trail template location - used when rendering the Audit Trail to PDF
aw.audit.pdf.ftl.template=auditTrailTemplate.ftl
aw.audit.pdf.css.template=auditTrailTemplate.css

#ESignature template location - used when applying an eSignature to form or workflow doc
aw.esig.ftl.template=eSignature-template.ftl
aw.esig.css.template=eSignature-template.css

#Delegate and reassign properties
wizard.delegate.signature.wording=on behalf of

#Extensions
wizard.ext.xml=xml

#Naming prefixes and suffixes
wizard.role.suffix=_Role
wizard.activities.suffix=_Activities
wizard.page.set.prefix=page_set_

#Task reminder notifications
wizard.email.enableReminders=true
wizard.email.reminderFromEmail=wizard-reminder@tsgrp.com

wizard.folderTagsAttr=
wizard.folderTag=
wizard.mailMerge.type=Controlled Document

#Controlled Document object type
wizard.controlled.doc.type=Controlled Document

#Periodid Review Attributes
wizard.periodic.review.window=90
wizard.periodic.review.default.group=wizard_administrators

#Change this email to a distribution list that should receive Periodic Review email alerts
wizard.periodic.review.default.email=nobody@tsgrp.com

#Document status of objects that are eligable for Periodic Review
wizard.periodic.review.status=Effective

#Make Effective Attributes
#Document status of objects that are eligable for promotion into effective state
wizard.make.doc.effective.status=Approved

#Obsolete Attributes.  If true, previous superseded versions (if any) will also be obsoleted.
wizard.obsolete.all.major.versions=false

#Default Form Approval Report
formApprovalReport.ftl.file=form-approval-report.ftl


wizard.lifecycle.repoNames.draftFormState={http://www.activewizard.com/model/content/1.0}formDraft
wizard.lifecycle.repoNames.inReviewFormState={http://www.activewizard.com/model/content/1.0}formInReview
wizard.lifecycle.repoNames.pendingApprovalFormState={http://www.activewizard.com/model/content/1.0}formPendingApproval
wizard.lifecycle.repoNames.approvedFormState={http://www.activewizard.com/model/content/1.0}formApproved
wizard.lifecycle.repoNames.closedFormState={http://www.activewizard.com/model/content/1.0}formClosed
wizard.lifecycle.repoNames.cancelledFormState={http://www.activewizard.com/model/content/1.0}formCancelled

wizard.lifecycle.repoNames.draftControlledDocState={http://www.tsgrp.com/model/tsg/1.0}draft
wizard.lifecycle.repoNames.inReviewControlledDocState={http://www.tsgrp.com/model/tsg/1.0}inReview
wizard.lifecycle.repoNames.pendingApprovalControlledDocState={http://www.tsgrp.com/model/tsg/1.0}pendingApproval
wizard.lifecycle.repoNames.approvedControlledDocState={http://www.tsgrp.com/model/tsg/1.0}approved
wizard.lifecycle.repoNames.effectiveControlledDocState={http://www.tsgrp.com/model/tsg/1.0}effective
wizard.lifecycle.repoNames.supersededControlledDocState={http://www.tsgrp.com/model/tsg/1.0}superseded
wizard.lifecycle.repoNames.obsoleteControlledDocState={http://www.tsgrp.com/model/tsg/1.0}obsolete

wizard.lifecycle.repoNames.qualityDraftDocState={http://www.tsgrp.com/model/tsg/1.0}qualityDraft
wizard.lifecycle.repoNames.qualityInReviewDocState={http://www.tsgrp.com/model/tsg/1.0}qualityInReview
wizard.lifecycle.repoNames.qualityPendingApprovalDocState={http://www.tsgrp.com/model/tsg/1.0}qualityPendingApproval
wizard.lifecycle.repoNames.qualityApprovedDocState={http://www.tsgrp.com/model/tsg/1.0}qualityApproved
wizard.lifecycle.repoNames.qualityEffectiveDocState={http://www.tsgrp.com/model/tsg/1.0}qualityEffective
wizard.lifecycle.repoNames.qualitySupersededDocState={http://www.tsgrp.com/model/tsg/1.0}qualitySuperseded
wizard.lifecycle.repoNames.qualityObsoleteDocState={http://www.tsgrp.com/model/tsg/1.0}qualityObsolete

#audit trail template location - used when rendering the Audit Trail to PDF
aw.audit.pdf.template.location=classpath:alfresco/module/com.tsgrp.opencontent/templates/auditTrailTemplate.htm

#eSignature template location - used when applying an eSignature to form or workflow doc
aw.esig.template.location=classpath:alfresco/module/com.tsgrp.opencontent/templates/eSignatureTemplate.htm

chain.versionable.move.minor.version.associations=aw:workflowDocument

chain.versionable.legacy.types=aw:legacyQualityDocument,aw:legacyControlledDocument

#These are the behaviors we want to disable by default when working with chained versionable.
#Behaviors listed here (prefix:qname) will not be fired when a new version is created.
#tsg:renditioned,tsg:qualityDraft,etc.
#These are values that should be disabled for chain versioning, if using autofile and chain versionable then af:autofiled needs to be added to this list of behaviors to disable in your project overrides
chain.versionable.new.version.behaviors.disable=tsg:qualityDraft,tsg:qualityInReview,tsg:qualityPendingApproval,tsg:qualityApproved,tsg:qualityEffective,tsg:qualitySuperseded,tsg:qualityObsolete,tsg:controlled,tsg:qualityControlled,tsg:draft,tsg:pendingApproval,tsg:effective,tsg:approved,tsg:superseded,tsg:obsolete,tsg:inReview,tsg:renditioned

# Core module default property values.
# DO NOT change this file unless you are adding new properties that need a default value. 
# Use the project-placeholders.properties file for project specific changes that must be made.
# Use the override-placeholders.properties file for environment specific changes that must be made.

#Application root path - will most likely need to be overwritten by all non-dev projects to something like http://myserver/hpi
# Note - this property assumes one application is using OC, which is _usually_ the case.  If not, then consider this
# the default application root URL...
application.root.url=http://localhost:9000

#This value is used for getting the default application root for email links. We assume these should be the same.
application.webapp.name=ocms

#Toggle that will secure cookies created by this application
application.secureBrowserCookies=false

# Action Thread Manager default properties. This manages the amount of threads for actions that will be processed
# asynchronously and potentially queued depending on how these properties are configured
# maxThreads - The most action request threads that can be running at a single time.  Setting this property to 0 disables thread limiting.
# maxQueueSize - The maximum number of action requests that will back up into the queue. Unused if maxThreadCount is not defined.
# idleThreadKeepAliveTime - The maximum idle time (in milliseconds) a thread will be kept alive. Unused if maxThreadCount is not defined.
oc.action.threadManager.maxThreads=5
oc.action.threadManager.maxQueueSize=50
oc.action.threadManager.idleThreadKeepAliveTime=5000

# Email default properties (These are blank on purpose - your project should override them in a 
# project-placeholders or override-placeholders file)
oc.email.smtp.host=
oc.email.smtp.user=
oc.email.smtp.password=
oc.email.smtp.default.from=
oc.email.smtp.port=
oc.email.smtp.protocol=
oc.email.smtp.auth=
oc.email.smtp.starttls.enable=
oc.email.smtp.starttls.required=

#Properties for cloud-based email services
oc.email.serviceUrl.google=docs.google.com,drive.google.com
oc.email.serviceUrl.oneDrive=onedrive.live.com
oc.email.serviceUrl.dropbox=dropbox.com
oc.email.serviceUrl.oxygen=www.oxygencloud.com

#Properties for EmailUtil that we use to filter out small images.
oc.email.filterAttachments.image.minHeight=150
oc.email.filterAttachments.image.validImageTypes=image/png,image/jpeg,image/gif,image/tiff

#Comma separated list of types (OC Bean Names) that should NOT check for modified dates in RESTContent.  If a type is listed
# here, RESTContent#getContent will never return a 304 (Not Modified).
#
#	Note that as of 1/2015, this list does NOT automatically pick up subtypes.  All types must be listed explicitly.
#
content.getcontent.nocache.types=

#Whether or not we only want to retrieve thumbnails for only images
content.getThumbnails.imagesOnly=false

#If set to true, will create a map of the changed properties if there are any before/after update object events configured.
#Not supported in Alfresco.
content.createChangedPropertiesMap.mode=false

#If set to true, will send a flag to update object events specifying whether the version is going from major to minor.
#Will fetch the object's original properties from the docbase if necessary. Not supported in Alfresco.
content.forwardVersionLabelTransitionFlag.mode=false

#Key needed to authenticate request in uploadAsAdmin endpoint
rest.clientKey=3a973904-3b72-4808-a73b-a3a190165378

# Presigned url expiration time, in seconds (i.e. 900 = 15 minutes)
content.presigned.url.max.age=900

# Default name for FTL and CSS files for the exportSearchResultsToPDF action
exportSearch.ftl.file=export-search-results-pdf-template.ftl
exportSearch.css.file=export-search-results-pdf-template.css
exportSearch.ftl.title=Export Search Results To PDF Report

# Default name for FTL and CSS files for the folderNotes action
folderNotes.ftl.file=generic-html-table-template.ftl
folderNotes.css.file=generic-html-table-template.css
folderNotes.ftl.title=Print of Note
folderNotes.ftl.tableTitle=Note Properties:

# Default name for FTL and CSS files for the addDocument action
addDocument.ftl.file=generic-html-table-template.ftl
addDocument.css.file=add-document-coverpage-template.css
addDocument.ftl.tableTitle=Document Properties:

#latest default assumes tsg compliance solution
#NOTE: this latest flag isn't necessarily used in all underlying repos (ex. alfresco doesn't use it). 
latest.version.label=LATEST

#latest default assumes tsg compliance solution
#NOTE: this current flag isn't necessarily used in all underlying repos (ex. alfresco doesn't use it). 
current.version.label=CURRENT

#freemarker template classpath directory.  By default, FTLs and other templates are 
#in /classes, so this should be set to '/' (classpath root)
templates.classpath.dir=/

#images classpath dir - default in /classes/images
images.classpath.dir=images/

#license classpath dir - default in /classes/license - this is where the OC and external licenses (like Aspose) will live
license.classpath.dir=license/

#FilePath for licenses in DCTM
license.floating.file=FloatingLicense.l4j
license.text.file=TextLicense.l4j

#license's crytographic public key
license.publickey=30819f300d06092a864886f70d010101050003818d003081893032301006072a8648ce3d02002EC311215SHA512withECDSA106052b81040006031e0004b425a03f34d42f9a223bd6c3bb84807bab8bf43c6f7210164394ff8cG028181009d734b6ae880af5df5e0183c09eec13013a2083188b9a45f4648e820fd957aed8b73a6d6a4c33d4a216a405b4e223e2247fe774fff8ddcd64a6015378cd96d6b1dfb5a154416274d58bd7236b93545c15eb97ed84b0663deea0937e524da189903RSA4102413SHA512withRSA85bd448c244bc63db54383f0d9e7aaa8ef444b508e80eed9a42b10e824d759450203010001

#license fields as defined in L4J license manager
license.product.id=open-content-license
license.product.edition=1
license.product.version=1

# If the license will expire in less than this many days, flag the license as expiring soon
license.expiringSoonCounter=30

#URL of the server for license validation
license.server.url=http://license.tsgrp.com/algas/validateobk

# The isInstancePrimaryNode flag is used to determine whether or not we should allow for an instance of OpenContent to schedule
# configured jobs. We don't want to schedule jobs on secondary nodes in a clustered environment. By overriding the default value of
# the isInstancePrimaryNode to false in the external properties of a secondary node, the OpenContentJobManager will not schedule any
# configured jobs for that instance.
oc.isInstancePrimaryNode=true

#jwt authentication configurations
authentication.jwt.audience=third-party-integration
authentication.jwt.issuer=tsg
authentication.jwt.minutesUntilExpiration=1
authentication.jwt.secret=@{VMYAwxcNXpbQ+zqtydeFsMLVtZA18sn/vz9plVF3z8zH2So02eqM3w==}

#invalid characters - these characters are not allowed in object names
invalid.object.name.characters=/\:*?"<>|


# This path should exist in the repo and is where client application configs will be created/stored.
# NOTE: This is currently only used by HPI, which redefines it's own path.  There is currently no generic config storage implemented.
# NOTE: A trailing slash is required.
restConfigService.rootpath=/OpenContent/config/
preferencesService.userPreferencesBasePath=/OpenContent/
preferencesService.userPreferencesRootPath=/user/

# Rendition Queue Priority - Currently only implemented for Alfresco 
# queue.priority.values=1-5 // this will allow renditions to have priorities from 1 to 5
# Default value is 0. Documents with priority 0 will be processed before documents with no priority
queue.priority.values=0

#sso.enabled= true or false. SSO endpoint exposed to get a ticket and authenticate a user. Implemented for Alfresco but not for other docbases. By default false 
#client.authentication.key - unique guuid. 
#If sso.enabled was true and you defined a client key. If you have the same client key in the header and username in the URL you can get a ticket to authenticate you.

sso.enabled=false

client.authentication.key=

# If an OCR implementation is included in your project this flag can be set to true to give context to other
# modules that there is an implemented OCR module
# This is external from the repository performing OCR
ocr.module.enabled=false

# PDF Util will use this password to lock PDFs when the encryptPDF method is called
lock.pdf.with.password=

#Properties for rendition checking and priority upgrading downloaded and emailed collections
#only needed for async renditioning
collection.sleepTime.RenditionCheck=1000
priority.upgrade.value.when.checking.renditioning=1

# IF configured for a type, the value of the property specified will be the name of any downloaded content
# Use "namespace:type" for types and  use OCO style for the property e.g. namespace_property
# e.g. insuranceDemo:claimsDocument~aw_status,cm:Document~cm_title
#oc.download.fileNameMask.typeToProperty=insuranceDemo:claimsDocument~aw_status,cm:Document~cm_title

# set these in external props file
kira.base.url=
kira.api.key=

#Should the Folder/Document Notes action set a parent path or have no parent.
folder.notes.parentless.mode=false

# EXTERNAL RENDITIONING ========================
queue.task.url=failover:(tcp://localhost:61616)
queue.task.queue=RENDITION.TASK.QUEUE

rendition.core.pool.size=20
rendition.max.pool.size=30
rendition.queue.capacity=10000

# EXTERNAL NOTIFICATION PROPERTIES
send.external.notifications=false

# Checkout/checkin folder name to cloud for office online
office.online.folder=OCMS_Working_Copies

#The root to configs is as follows:  hpi.default.rootPath/<ApplicationID>/hpi.default.configDir
hpi.default.rootPath=/hpi/

#The name of the configuration folder containg templates. The path to config templates folder is hpi.default.rootPath/<ApplicationID>/hpi.default.configTemplatesFolderName
hpi.default.configTemplates.folderName=ocmsTemplates

# Types of any template documents used in OCMS Admin Config. The properties from these listed types will be
# imported/exported by config archiver when it finds any template documents.
hpi.default.configTemplates.whitelistedTypes=tsgCaptureTemplate,tsgTemplate

# JMS message destination
jms.message.url=failover:(tcp://localhost:61616)?timeout=3000
jms.message.destination=messageQueue1
jms.custom.event.key=ACTIVEMQ_JMS

# Alfresco embedded module default property values.
# DO NOT change this file unless you are adding new properties that need a default value. 
# Use the project-placeholders.properties file for project specific changes that must be made.
# Use the override-placeholders.properties file for environment specific changes that must be made.

# The name of the association for a parent-child "collection" relationship.
collection.relation=hpi:collectionItem

#folder note specific properties for alfresco
hpi.foldernote.relationName=hpi:folder_note
# Alfresco specific properties for OpenAnnotate.
annotation.typeName=Annotation
annotation.relationName={http://www.tsgrp.com/model/openannotate/1.0}annotates
annotation.annotationObjectNameParams=%{UUID}%
annotation.videoScreenshotObjectNameParams=%{UUID}%.jpeg
redaction.unredactedTypeName=Unredacted
redaction.unredactedRelationName={http://www.tsgrp.com/model/openannotate/1.0}original
redaction.enableOnMoveNodeBehavior=true
redaction.enableOnUpdatePropertiesBehavior=true
# We can update an attribute after it is autonumbered with our controlled print
annotation.controlledPrintAutoNumberAttr=
annotation.controlledPrintGroups=hpi_administrators
annotation.controlledPrintObjectTypes=Controlled Documents
annotation.screenshotAspectRepoName=oa:videoScreenshot
annotation.linkedVideoRelationRepoName=oa:linkedVideo
annotation.screenshotTimeMillisPropRepoName=oa:screenshotTimeMillis
annotation.screenshotWidthPropRepoName=oa:screenshotWidth
annotation.screenshotHeightPropRepoName=oa:screenshotHeight
annotation.screenshotPropsToSkipRepoName=
annotation.screenshotTag=
annotation.annotationPath=/OpenAnnotate/Annotations/%{LOGINNAME}%
annotation.annotationOwnerProperty=creator
annotation.oaaaSBaseUrl=http://openannotate.tsgrpaws.com:9080/OpenAnnotate/login/stored.htm

#template classpath directory.  For alfresco, we move FTLs and other templates to the OC module folder
templates.classpath.dir=/alfresco/module/com.tsgrp.opencontent/templates/

#license classpath dir - default in /classes/license
license.classpath.dir=/alfresco/module/com.tsgrp.opencontent/license/

#images classpath dir
images.classpath.dir=/alfresco/module/com.tsgrp.opencontent/images/

#FilePath for licenses in alfresco
license.classpath.Floating.dir=alfresco/module/com.tsgrp.opencontent/license/FloatingLicense.l4j
license.classpath.Text.dir=alfresco/module/com.tsgrp.opencontent/license/TextLicense.l4j

# This is used by 3.hpi module. Ignore if not building HPI.
hpi.tags.trackingattr=hpi_folderTags

# PDF splitter action relation 
hpi.splitPDFRelationName={http://www.tsgrp.com/model/hpi/1.0}childDocuments

# flag to determine whether to delete minor versions when creating a new x.0 version of a quality document.
# defaults to true  
alfresco.qualityDocuments.deleteMinorVersions=true

#flag for multi tenancy. This tells OC whether or not to run in multi-tenancy mode.
alfresco.multitenancy.enabled=false

#Queued Renditioning Configurations
#Maximum number of rendition threads to be exectued 
max.num.renditioning.threads=1

#Max number of retries (in addition to renditioning implementation's retires)
max.num.rendition.retries=1

#Query used to queue up documents to renditions
queue.query=ASPECT:tsg\\:renditioning AND -ASPECT:tsg\\:renditionFailed

#Defines the primary rendition server. All other Alf instances need to be set to false
queueRendition.primaryServer=true

#List of servers that take precedence over this one. (Ex. http://tsgdevalf6/alfresco/OpenContent. Path to OC must be included in each entry
#(Ex. Server B should have link to Server A listed. Server C would have links to Servers A and B listed)
queueRendition.precedingServers=

# The number of maximum results that Alfresco should return when querying the audit trail.  Audit results will be returned in
# reverse order, so if set to 1000, this will be the most recent 1000 audit events.
# Note - prior to Alfresco 5.1, it is possible to set this to -1 to get all results.
audit.query.max.results=1000

# Whether or not we want visitors to the site to be able to create a user without a ticket
alfresco.ticketlessCreateUser=false

#if group everyone is cached, the page size to use when fetching the cached values. 
#not used otherwise.
cache.groupeveryone.pagesize.alfrescouser=1000
#for the alfresco user cache, the list of groups to cache. 
cache.groupsToCache.alfrescouser=GROUP_EVERYONE|GROUP_wizard_contributors
#whether the alfresco user cache should populate on startup
cache.populate.startup.alfrescouser=false

#Set spring-configured cheater for legacyId
property.legacyId=oa_legacyId

#A flag to tell OpenContent if the Alfresco Chained Versionable module is currently enabled and installed.
alfresco.chained.version.enabled=true

#these are the types that we DO NOT want chain versionable to apply to, if enabled.
chain.versionable.legacy.types=
#These are the asssociations we want to move -across- major versions when a node is versioned.
chain.versionable.move.major.version.associations=
#These are the associations we want to move across -minor- versions when a node is versioned.
chain.versionable.move.minor.version.associations=

#These are the behaviors we want to disable by default when working with chained versionable.
#Behaviors listed here (prefix:qname) will not be fired when a new version is created.
#tsg:renditioned,tsg:qualityDraft,etc.
#These are values that should be disabled for chain versioning, if using autofile and chain versionable then af:autofiled needs to be added to this list of behaviors to disable in your project overrides
chain.versionable.new.version.behaviors.disable=tsg:renditioned

#defaults for short link generator
shortLink.baseUrl=
shortLink.pinLength=
shortLink.version=

#desginators we use to insert Alfresco DB IDs to the SQL query translator
sqlQueryTranslator.nodeReplaceDesignator=@node@
sqlQueryTranslator.qnameReplaceDesignator=@qname@
sqlQueryTranslator.storeReplaceDesignator=@store@
sqlQueryTranslator.mimetypeReplaceDesignator=@mimetype@
sqlQueryTranslator.encodingReplaceDesignator=@encoding@
sqlQueryTranslator.localeReplaceDesignator=@locale@

#Any Alfresco thumbnails we consider viewable. These should be larger/higher quality thumbnails, like used in the doc viewer
display.allowedViewableThumbnails=pdf,imgpreview