## Overview

The Chained Action Executer gives you the ability to control the execution of multiple action executers from within the context of a single action executer. With this, executing a single action from HPI gives you the ability to execute multiple OC actions in a particular order, or execute some but not all actions based on parameters sent over in the execution of the action.

## Configurations

### SubActions
All actions that should be made available for execution within the Chained Action Executer

### Required Conditions 
All required conditions that must be true for the chained action to show up in HPI. This should be `condition-alwaystrue` unless using `ignoreSubActionConditionEvals`. See `Ignore SubAction Condition Evaluators`below.

### Non-Required Conditions
All non-required conditions actions will be evaluated by the chained action. This should be `condition-alwaystrue` unless using `ignoreSubActionConditionEvals`. See `Ignore SubAction Condition Evaluators`below.

### Grouped Conditions
Further conditions that must be met to show the action, supporting both AND and OR. This should be `condition-alwaystrue` unless using `ignoreSubActionConditionEvals`. See `Ignore SubAction Condition Evaluators`below.

### Ignore SubAction Conditions
When using a Chained Actions Executer, all conditions on all subActions are evaluated and must return `true` in order for the chained action to be shown. If you want to ignore all subAction conditions and define your own Required, Non-Required, and Grouped Conditions, set `ignoreSubActionConditionEvals` to `true` and configure the necessary conditions on the chained action executer accordingly.

*NOTE*: This flag simply ignores the conditions when evaluating if the action should appear or not for the user, it does not affect the action's execution itself. (i.e. if a subAction has `condition-write-conditionevaluator`, `ignoreSubActionConditionEvals` is used, and the conditions configured on the chained action executer give a user that does not have write ability on the given object access to the action, executing that action will result in a failure in OC)

## Configuring a Chained Action
Below is an example of a configured chained action bean (EmailWithFolderNotesActionExecuter):

    <bean id="action-sendEmail" class="com.tsgrp.opencontent.core.action.executer.EmailWithFolderNoteActionExecuter" parent="AbstractActionExecuter" scope="prototype">
		<property name="ignoreSubActionConditionEvals" value="false" />
                <property name="subActionsList">
			<list>
				<ref bean="sendEmail-chained"/>
				<ref bean="folderNotes-chained"/>
			</list>
		</property>
		<!-- this is here, because we need it for spring to call the setRequiredConditions method -->
		<property name="requiredConditionEvaluatorList">
			<list>
				<value>condition-alwaystrue</value>
			</list>
		</property>
		<!-- this is here, because we need it for spring to call the setNonRequiredConditions method -->
		<property name="nonRequiredConditionEvaluatorList">
			<list>
				<value>condition-alwaystrue</value>
			</list>
		</property>
		<property name="groupedConditionEvaluatorList">
			<list>
				<list>
					<value>condition-alwaystrue</value>
				</list>
			</list>
		</property>
		<property name="description" value="Sends an email and can be configured to then attach a folder note to the email object."/>
	</bean>

