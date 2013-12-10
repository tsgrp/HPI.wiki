Chained actions allow multiple actions to be fired in sequence.

###Configuration###

Within OpenContent, where you are configuring your action (probably project-bean-config), create a bean that lists the actions in the order they should be fired. In addition to the list of actions, you'll need to set both required and non-required properties to always be true so that the chained executor can process all of the actions' conditions.

Here's an example, from Send Email with Folder Notes:

	<bean id="action-sendEmail" class="com.tsgrp.opencontent.core.action.executer.EmailWithFolderNoteActionExecuter" parent="AbstractActionExecuter" scope="prototype">
		<property name="subActionsList">
			<list>
				<ref bean="sendEmail"/>
				<ref bean="action-folderNotes"/>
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
		<property name="description" value="Chained action that sends an email and then creates a folder note for that email."/>
	</bean>