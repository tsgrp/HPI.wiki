Picklists have always been somewhat of a pain in the past, so we are trying to make this a little bit simpler going forward. This is the basics for how to set up basic picklists.

## ProjectPicklists Bean Set-up

project-bean-config.xml - This is the file where you will create your picklists. This should be the only file you need to alter to make your picklists work. Picklists will be stored as a map in OC, read in from a spring bean. The key will be the name of the picklist and the value will be the query to get the picklist labels/values from documentum. First, create your bean as below (the bean id, class, and property name must match this for your picklist bean to be picked up):
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
    <property name="sourceMap">
        <map>
        </map>
    </property>
</bean>
```
## Map Entries

So, now that you have your map bean set up, it is time to add entries. The key will be the name of the picklist that will show up in Admin when you want to use it for a dropdown. It can be whatever you want, but the names must be unique. All picklist values and labels will be stored in tables. The value for each entry will be the query necessary to get the values/labels. A few things to note:

1. The value must be the first column/attribute of the query to come back, i.e. the first thing listed in the select clause of the query.

2. If there is only one column/attribute returned in the query, the values in that column/attribute will be used for each picklist entry's value and label.

3. If there are more than one column/attribute returned, only the first two will be used. The first column/attribute will be used for the value, and the second will be used for the label. 

4. If the query that gets run does not return any rows/results, an empty list of items will be returned.

### How To Set-Up Your Queries

Basic set-up for all queries should be something like this:

`select value_column, label_column from your_table`

Or:

`select value_and_label_column from dm_dbo.picklist_table`

Your where clause, if needed, will need to be something like this:

`where attr_one='$attr-one-val$'`

In this case, $attr-one-val$ will be replaced by a value when the query is run. The value will be keyed by what is between the '$'s in the hpi code. In this case, it would be attr-one-val. It is important that these are unique within each query. For example, you couldn't have a second $attr-one-val$ token in the above where clause. Note: for string values, the single quotes must be included in the query!

These tokens will be used in cascading queries and possibly other scenarios as well.


Here is an example ProjectPicklists bean:
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
   <property name="sourceMap">
        <map>
           <entry key="picklist_one" value="select value_column, label_column from dm_dbo.picklist_one"/>
	   <entry key="one_column_picklist" value="select value_column from dm_dbo.one_column_picklist"/>
           <entry key="cascading_picklist" value="select value_column, label_column from dm_dbo.picklist_one where my_attr='$my_attr_val$'"/>
           <entry key="double_cascading_picklist" value="select value_column, label_column from dm_dbo.picklist_one where my_attr='${my_attr_val}' and num_attr &lt; $num_attr_val$"/>
        </map>
    </property>
</bean>
```

## HPI Admin Set-up

1. If it hasn't been created yet, you will need to create your picklist config by clicking 'Create Config'. The name isn't important.

2. In the dropdown, choose 'OpenContent'. You should now see a dropdown appear with the name of the keys in your 'ProjectPicklists' bean you created. 

3. Pick the picklist you want to use and give it a name. Click 'Add'. It should be added to the list of picklists. 

4. Select a picklist in the list and you can see all the possible values for the picklist and you can choose a value in the list to be the default for the input that the picklist is used for. Delete the picklist by clicking the x next to the name of the picklist (below the list of picklists) after selecting it.

5. When finished configuring your picklists, click 'Save Config' to save the changes.

6. In the Object Type Config, click the 'Edit Attributes' button. Change the 'Control Type' of the desired attribute to a picklist-enabled control (dropdown, autocomplete, etc). You will see a dropdown of possible picklists and the question 'Is cascading?'. Select 'true' for this question and another dropdown will show up. 

7. That dropdown will have a list of all the attributes for that object. Select which one your picklist will rely on.

7. Save the OTC. Now, when that attribute shows up, the picklist will be used to populate the dropdown.