Picklists have always been somewhat of a pain in the past, so we are trying to make this a little bit simpler going forward. This is the basics for how to set up basic picklists (no cascading).

### ProjectPicklists Bean Set-up

project-bean-config.xml - This is the file where you will create your picklists. This should be the only file you need to alter to make your picklists work. Picklists will be stored as a map in OC, read in from a spring bean. The key will be the name of the picklist and the value will be the query to get the picklist labels/values from documentum. First, create your bean as below (the bean id, class, and property name must match this for your picklist bean to be picked up):
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
    <property name="sourceMap">
        <map>
        </map>
    </property>
</bean>
```
### Map Entries

So, now that you have your map bean set up, it is time to add entries. The key will be the name of the picklist that will show up in Admin when you want to use it for a dropdown. It can be whatever you want, but the names must be unique. All picklist values and labels will be stored in tables. The value for each entry will be the query necessary to get the values/labels. A few things to note:

1. The value must be the first column/attribute of the query to come back, i.e. the first thing listed in the select clause of the query.

2. If there is only one column/attribute returned in the query, the values in that column/attribute will be used for each picklist entry's value and label.

3. If there are more than one column/attribute returned, only the first two will be used. The first column/attribute will be used for the value, and the second will be used for the label. 

4. If the query that gets run does not return any rows/results, an empty list of items will be returned.

Basic set-up for all queries should be something like this:

`select value_column, label_column from dm_dbo.picklist_table`

Or:

`select value_and_label_column from dm_dbo.picklist_table`

Now, your bean should look something like this:
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
   <property name="sourceMap">
        <map>
           <entry key="picklist_one" value="select value_column, label_column from dm_dbo.picklist_one"/>
	    <entry key="one_column_picklist" value="select value_column from dm_dbo.one_column_picklist"/>
        </map>
    </property>
</bean>
```

You should now have the ability to use picklists in HPI. Make sure to set up your picklist config in Admin, and then your picklists should be available on object attributes when you select 'dropdown'.