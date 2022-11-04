# This page has been moved to the alfresco docs

ocPermissionDefinitions.xml

```xml
<permissions>

	<!-- Namespaces used in type references -->

	<namespaces>
		<namespace uri="http://www.alfresco.org/model/system/1.0" prefix="sys"/>
		<namespace uri="http://www.alfresco.org/model/content/1.0" prefix="cm"/>
		<namespace uri="http://www.alfresco.org/model/wcmmodel/1.0" prefix="wcm"/>
		<namespace uri="http://www.alfresco.org/model/wcmappmodel/1.0" prefix="wca"/>
		<namespace uri="http://www.activewizard.com/model/content/1.0" prefix="aw" />
		<namespace uri="http://www.tsgrp.com/model/openannotate/1.0" prefix="oa" />

	</namespaces>

	<!-- aw:doc permissions for forms and other aw docs -->
	<permissionSet type="aw:doc" expose="selected">

		<permissionGroup name="wizard_form_draft" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="wizard_form_in_review" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="wizard_form_in_review_edit" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>

		<permissionGroup name="wizard_form_pending_approval" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
		</permissionGroup>
		
		<permissionGroup name="wizard_form_pending_approval_edit" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="wizard_form_approved" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>
		
		<permissionGroup name="wizard_form_closed" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>
		
		<permissionGroup name="wizard_form_cancelled" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>
		
		<permissionGroup name="wizard_form_cancelled_relate" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
		</permissionGroup>
	</permissionSet>
	
	<!-- permissions for controlled docs in the system -->
	<permissionSet type="cm:content" expose="selected">	
		<permissionGroup name="controlled_doc_draft" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_draft_readonly" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>

		<permissionGroup name="controlled_doc_draft_delete" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="sys:base" permissionGroup="Delete" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_in_review" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_in_review_edit" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_pending_approval" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_pending_approval_edit" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_approved" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_approved_edit" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_effective" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_effective_edit" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
		<permissionGroup name="controlled_doc_superseded" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>

		<!-- For clients who want to expose superseded documents for property edit.  
			 Note that actually versioning a superseded document _will fail_.  Care must be made
			 in the calling application to only allow property edit, not document editing.  -->
		<permissionGroup name="controlled_doc_superseded_edit" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
		</permissionGroup>

		<permissionGroup name="controlled_doc_obsolete" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
		</permissionGroup>

	</permissionSet>

	<!-- oa:unredacted permissions for the original versions of redacted content -->
	<permissionSet type="oa:unredacted" expose="selected">

		<permissionGroup name="redaction_admin" expose="false">
			<includePermissionGroup type="sys:base" permissionGroup="Read"/>
			<includePermissionGroup type="sys:base" permissionGroup="Write"/>
			<includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
			<includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
			<includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
		</permissionGroup>
		
	</permissionSet>

</permissions>
```

```xml
<util:map id="permissionsModel">
    <entry key="aw:qualityDocument"     value-ref="permissions_aw_quality_document"/>
    <entry key="aw:controlledDocument"  value-ref="permissions_aw_controlled_document"/>
    <entry key="aw:psi"                 value-ref="permissions_aw_psi"/>
</util:map>

<util:map id="permissions_aw_quality_document">
    <!-- quality doc security -->
    <entry key="${wizard.lifecycle.repoNames.qualityDraftDocState}"             value-ref="controlledDocDraftPermissions" />
    <entry key="${wizard.lifecycle.repoNames.qualityInReviewDocState}"          value-ref="controlledDocInReviewPermissions" />
    <entry key="${wizard.lifecycle.repoNames.qualityPendingApprovalDocState}"   value-ref="controlledDocPendingApprovalPermissions" />
    <entry key="${wizard.lifecycle.repoNames.qualityApprovedDocState}"          value-ref="controlledDocApprovedPermissions" />
    <entry key="${wizard.lifecycle.repoNames.qualityEffectiveDocState}"         value-ref="controlledDocEffectivePermissions" />
    <entry key="${wizard.lifecycle.repoNames.qualitySupersededDocState}"        value-ref="controlledDocSupersededPermissions" />
    <entry key="${wizard.lifecycle.repoNames.qualityObsoleteDocState}"          value-ref="controlledDocObsoletePermissions" />
    <entry key="{http://www.tsgrp.com/model/openannotate/1.0}unredacted"        value-ref="unredactedPermissions" />
</util:map>

<util:map id="permissions_aw_controlled_document">
    <!-- controlled doc security -->
    <entry key="${wizard.lifecycle.repoNames.draftControlledDocState}"				value-ref="controlledDocDraftPermissions" />
    <entry key="${wizard.lifecycle.repoNames.inReviewControlledDocState}"			value-ref="controlledDocInReviewPermissions" />
    <entry key="${wizard.lifecycle.repoNames.pendingApprovalControlledDocState}"	value-ref="controlledDocPendingApprovalPermissions" />
    <entry key="${wizard.lifecycle.repoNames.approvedControlledDocState}"			value-ref="controlledDocApprovedPermissions" />
    <entry key="${wizard.lifecycle.repoNames.effectiveControlledDocState}"			value-ref="controlledDocEffectivePermissions" />
    <entry key="${wizard.lifecycle.repoNames.supersededControlledDocState}"		    value-ref="controlledDocSupersededPermissions" />
    <entry key="${wizard.lifecycle.repoNames.obsoleteControlledDocState}"			value-ref="controlledDocObsoletePermissions" />
    <!-- redaction security -->
    <entry key="{http://www.tsgrp.com/model/openannotate/1.0}unredacted"	value-ref="unredactedPermissions" />
</util:map>

<util:map id="permissions_aw_psi">
    <!-- form security -->
    <entry key="${wizard.lifecycle.repoNames.draftFormState}"				value-ref="wizardFormDraftPermissions" />
    <entry key="${wizard.lifecycle.repoNames.inReviewFormState}"			value-ref="wizardFormInReviewPermissions" />
    <entry key="${wizard.lifecycle.repoNames.pendingApprovalFormState}"		value-ref="wizardFormPendingApprovalPermissions" />
    <entry key="${wizard.lifecycle.repoNames.approvedFormState}"			value-ref="wizardFormApprovedPermissions" />
    <entry key="${wizard.lifecycle.repoNames.closedFormState}"				value-ref="wizardFormClosedPermissions" />
    <entry key="${wizard.lifecycle.repoNames.cancelledFormState}"			value-ref="wizardFormCancelledPermissions" />
    <!-- redaction security -->
    <entry key="{http://www.tsgrp.com/model/openannotate/1.0}unredacted"	value-ref="unredactedPermissions" />
</util:map>

<!-- individual FORM draft, inReview, pendingApproval, approved, and closed permissions maps keyed by the group name -->
<util:map id="wizardFormDraftPermissions">
    <entry key="GROUP_wizard_contributors" value="wizard_form_draft" />
</util:map>
<util:map id="wizardFormInReviewPermissions">
    <entry key="GROUP_wizard_contributors" value="wizard_form_in_review" />
</util:map>
<util:map id="wizardFormPendingApprovalPermissions">
    <entry key="GROUP_wizard_contributors" value="wizard_form_pending_approval" />
</util:map>
<util:map id="wizardFormApprovedPermissions">
    <entry key="GROUP_wizard_contributors" value="wizard_form_approved" />
    <!--  All users should be able to view approved forms. -->
    <entry key="GROUP_EVERYONE" value="wizard_form_approved" />
</util:map>
<util:map id="wizardFormClosedPermissions">
    <entry key="GROUP_EVERYONE" value="wizard_form_closed" />
</util:map>
<util:map id="wizardFormCancelledPermissions">
    <entry key="GROUP_EVERYONE" value="wizard_form_cancelled" />
    <entry key="GROUP_wizard_contributors" value="wizard_form_cancelled_relate" />
</util:map>

<!-- individual CONTROLLED DOC draft, inReview, pendingApproval, approved, and effective, superseded permissions maps keyed by the group name -->
<util:map id="controlledDocDraftPermissions">
    <entry key="GROUP_wizard_contributors" value="controlled_doc_draft" />
    <entry key="GROUP_wizard_doc_editors" value="controlled_doc_draft" />
</util:map>
<util:map id="controlledDocInReviewPermissions">
    <entry key="GROUP_wizard_contributors" value="controlled_doc_in_review" />
    <entry key="GROUP_wizard_doc_editors" value="controlled_doc_in_review" />
</util:map>
<util:map id="controlledDocPendingApprovalPermissions">
    <entry key="GROUP_wizard_contributors" value="controlled_doc_pending_approval" />
    <entry key="GROUP_wizard_doc_editors" value="controlled_doc_pending_approval" />
</util:map>
<util:map id="controlledDocApprovedPermissions">
    <!-- core gives ONLY wizard_administrators and wizard_doc_editors the ability to version approved documents -->
    <entry key="GROUP_wizard_contributors" value="controlled_doc_approved" />
    <entry key="GROUP_wizard_administrators" value="controlled_doc_approved_edit" /><!-- to be able to set effective date -->
    <entry key="GROUP_wizard_doc_editors" value="controlled_doc_approved_edit" /><!-- to be able to set effective date -->
    <entry key="GROUP_EVERYONE" value="controlled_doc_approved" />
</util:map>
<!-- core gives ONLY wizard_administrators and wizard_doc_editors the ability to version effective documents -->
<util:map id="controlledDocEffectivePermissions">
    <entry key="GROUP_wizard_contributors" value="controlled_doc_effective" />
    <entry key="GROUP_wizard_administrators" value="controlled_doc_effective_edit" />
    <entry key="GROUP_wizard_doc_editors" value="controlled_doc_effective_edit" /><!-- to be able to set effective date -->
    <entry key="GROUP_EVERYONE" value="controlled_doc_effective" />
</util:map>
<util:map id="controlledDocSupersededPermissions">
    <entry key="GROUP_wizard_administrators" value="controlled_doc_superseded" />
    <!-- does NOT give wizard_contributors any access -->
</util:map>
<util:map id="controlledDocObsoletePermissions">
    <entry key="GROUP_wizard_administrators" value="controlled_doc_obsolete" />
    <!-- does NOT give wizard_contributors any access -->
</util:map>

```