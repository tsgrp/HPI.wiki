###Overview###

Chained actions allow multiple actions to be fired in sequence.

This works using a new 'ChainedActionExecuter'. There are some important things to note when creating/using a chained action:

Required Conditions: All required conditions for all the actions to be executed must be true for the chained action to show up in HPI. Therefore, actions with conflicting conditions (i.e. objectCheckedIn and objectCheckedOut) will never show up. 

Non-Required Conditions: All non-required conditions for both actions will be evaluated by the chained action.

Mandatory Action Parameters: Any mandatory parameters needed for each action must be included in the parameters map for the chained action executer, or an error will be thrown.

Action 'Independence': The actions in the chained action executer must be 'independent' of each other. This means that you cannot use the result of one action as a parameter of the next action. If you do need this, look at the EmailWithFolderNoteActionExecuter which extends ChainedActionExecuter. 

###Bean Configuration###

Within OpenContent, where you are configuring your action (probably project-bean-config), create a bean that lists the actions in the order they should be fired. In addition to the list of actions, you'll need to include both a requiredConditionEvaluatorList and nonRequiredConditionEvaluatorList (condition-alwaystrue for both) so that the chained executor can pick up the mandatory properties for both of the actions to be executed.

Here's a dummy example (wouldn't work due to conflicting conditions on the actions), where you would checkout a document then cancel the checkout:

	<bean id="action-dummyAction" class="com.tsgrp.opencontent.core.action.executer.ChainedActionExecuter" parent="AbstractActionExecuter" scope="prototype">
		<property name="subActionsList">
			<list>
				<ref bean="action-checkout"/>
				<ref bean="action-cancelcheckout"/>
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
		<property name="description" value="Chained action that checks out a document and then cancels the checkout"/>
	</bean>

###Notes###

If you are creating a 'new' action, you will need a new action js/html in HPI.