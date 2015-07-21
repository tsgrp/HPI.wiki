This page details how to set up picklists for both Documentum and Alfresco. Unless otherwise noted, everything that follows applies to both Documentum and Alfresco. 

NOTE: To set up static picklists, head to the bottom of this page.


## ProjectPicklists Bean Set-up

project-bean-config.xml - This is the file where you will create your picklists. This should be the only file you need to alter to make your picklists work. Picklists will be stored as a map in OC, read in from a spring bean. First, create your bean as below (the bean id, class, and property name must match this for your picklist bean to be picked up):
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
    <property name="sourceMap">
        <map>
        </map>
    </property>
</bean>
```


## Map Entries

Now that your map bean is set up, it is time to add entries. The key will be the name of the picklist that will show up in HPI Admin when you want to use it for a dropdown. It can be whatever you want, but the names must be unique. The value for the entry will be either the query to get the label/value pairs from a Documentum table, or the query and other paramters to fetch the label/value pairs for Alfresco. If the query that gets run does not return any rows/results, an empty list of items will be returned.


## How To Set-Up Your Picklist Entries

### Documentum

Basic set-up for all queries should be something like this:

`select value_column, label_column from your_table`

Or:

`select value_and_label_column from dm_dbo.picklist_table`

Your where clause, if needed, will need to be something like this:

`where attr_one='$attr-one-val$'`

In this case, $attr-one-val$ will be replaced by a value when the query is run. The value will be keyed by what is between the '$'s in the hpi code. In this case, it would be attr-one-val. It is important that these are unique within each query. For example, you couldn't have a second $attr-one-val$ token in the above where clause. Note: for string values, the single quotes must be included in the query!

These tokens will be used in cascading queries and possibly other scenarios as well.

A few things to note when setting up your query:

1. The value must be the first column/attribute of the query to come back, i.e. the first thing listed in the select clause of the query.

2. If there is only one column/attribute returned in the query, the values in that column/attribute will be used for each picklist entry's value and label.

3. If there are more than one column/attribute returned, only the first two will be used. The first column/attribute will be used for the value, and the second will be used for the label.

Here is an example ProjectPicklists bean:
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
   <property name="sourceMap">
        <map>
           <entry key="picklist_one" value="select value_column, label_column from dm_dbo.picklist_one"/>
	   <entry key="one_column_picklist" value="select value_column from dm_dbo.one_column_picklist"/>
           <entry key="cascading_picklist" value="select value_column, label_column from dm_dbo.picklist_one where my_attr='$my_attr_val$'"/>
           <entry key="double_cascading_picklist" value="select value_column, label_column from dm_dbo.picklist_one where my_attr='$my_attr_val$' and num_attr &lt; $num_attr_val$"/>
        </map>
    </property>
</bean>
```

### Alfresco

Basic set-up for all entries should be in the following format:

`lucene|labelColumn,valueColumn|query|sortAttr`

In the above setup there are four parts:

1. The language to use for searching - currently **only lucene queries** are supported. **see below about datalist picklists**
2. The label and value columns to use. The value column is optional.
3. The actual query to execute.
4. The attribute to sort the returned results by (optional).

Here is an example ProjectPicklists bean:
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
   <property name="sourceMap">
        <map>
           <!-- selects cm:name (label) and sys:node-uuid (value) for all objects of type cm:content that contain the phrase 'banana' in their name. -->
           <entry key="twoColumnPicklist" value="lucene|cm:name,sys:node-uuid|TYPE:cm\:content AND @cm\:name:'banana'"/>
           <!-- selects cm:name (label and value) for all objects of type cm:content that contain the phrase 'banana' in their name. -->
	   <entry key="oneColumnPicklist" value="lucene|cm:name|TYPE:cm\:content AND @cm\:name:'banana'"/>
           <!-- selects cm:name (label and value) for all objects of type cm:content that contain the letters 'ban' followed by anything else in their name. -->
	   <entry key="wildCardCharPicklist" value="lucene|cm:name|TYPE:cm\:content AND @cm\:name:ban*"/>
           <!-- selects cm:name (label and value) for all objects of type cm:content that contain the phrase 'banana' in their name and sorts the results by cm:modified. -->
	   <entry key="sortPicklist" value="lucene|cm:name,sys:node-uuid|TYPE:cm\:content AND @cm\:name:'banana'|cm:modified"/>
        </map>
    </property>
</bean>
```

Check out [Lucene Alfresco syntax page](http://wiki.alfresco.com/wiki/Search#Simple_Queries) for more detailed information on writing queries. The [Apache Lucene Syntax page](http://lucene.apache.org/core/2_9_4/queryparsersyntax.html) is also helpful, but note there may be differences as the parser it uses may be different.

**Datalists**

Picklists with a datalist source may be configured, if the Alfresco and Share repositories have had the TSG Cascading Value Assistance Alfresco and Share AMPs installed. This configuration option is useful because this allows business users to maintain picklist values without IT involvement. 

***Create a Datalist***

1. Once the TSG Datalist AMPs have been installed (can be the regular value-assistance or cascading-value-assistance amps) navigate to Share. Navigate to a site and open up the "Data Lists" tab. (This might need to be configured using the site settings tool located in the upper right corner)

1. In the upper left hand corner click the "New List" button. 

1. Select one of the Value Assistance lists and give it a "title" then click save.

1. Add as many items as you would like.

***Setting up the bean entry***

After a datalist has been added in Alfresco or Share, use the following syntax to use the values as a picklist:

`datalist|datalistName`

For example, if a user has created a datalist named 'Business Departments', the entry key in the ProjectPicklists map would look like this:

```
<entry key="businessDepartments" value="datalist|Business Departments"/>
```

When using a cascading value assist datalist, using the above syntax will populate the picklist with the level 1 values and labels. If you want to use the other columns of the data list use a lucene query to get the desired result.

For example, if a user has a 3 level cascading value assist data list and the user wants to get the 3rd level values the map entry would look like this: 

```
<entry key="businessDepartments" value="lucene|cva:3LevelValue|TYPE:cva\:3LevelValueAssistanceListItem AND @cva\:2LevelValue:&quot;$attr_2_value$&quot; AND @cva\:1LevelValue:&quot;$attr_1_value$&quot;"/>
```

In the above query, the $ prefixed tokens should refer to the `OC Name` of the attribute you're cascading from.  For example, if you have a cascading data list for Region and Site, the region filter portion of the query may look like:

```
AND @cva\:1LevelValue:&quot;$tsg_region$&quot;
```

If there are mutliple datalists in the repository in order to ensure the picklist is pulling from the correct datalist, add the following line to the end of the query:

```
AND PARENT:&quot;{datalistObjectId}&quot;
```

Replace the {datalistObjectId} with the objectId of the datalist. The steps to get this objectId are listed below:

1. Log into Share, and navigate to the following location in the Repository: 

```
Repository/Sites/{mySiteName}/dataLists
```

1. Locate the picklist you are looking for (note: they are all just folders) by looking at the title next to the name (The names are all uuid's).

1. Hover over the desired picklist and click View Details.

1. On the right side of the page under locate the link under "Copy this link to share the current page" The objectId starts with "workspace://SpacesStore/" and goes to the end. Here is a sample objectId:

```
workspace://SpacesStore/40170716-2152-453e-8b22-b2b33151b834
```


## HPI Admin Set-up 

1. If it hasn't been created yet, you will need to create your picklist config by clicking 'Create Config'. The name isn't important.

2. In the dropdown, choose 'OpenContent'. You should now see a dropdown appear with the name of the keys in your 'ProjectPicklists' bean you created. 

3. Pick the picklist you want to use and give it a name. Click 'Add'. It should be added to the list of picklists. 

4. Select a picklist in the list and you can see all the possible values for the picklist and you can choose a value in the list to be the default for the input that the picklist is used for. Delete the picklist by clicking the x next to the name of the picklist (below the list of picklists) after selecting it.

5. When finished configuring your picklists, click 'Save Config' to save the changes.

## Setting up Cascading Picklists on a Form

1. In Form Config, select a form and click/add the Object Type you would like to work on.

1. Select/add the attribute you would like to make cascading. Change the control type to a type that supports picklists (eg. DropDown, AutoComplete, ReadioButton, etc...).

1. Select the options dropdown and select the desired picklist and then check the cascading check box.

1. Use the provided drop down to select the desired attributes that this specific attribute depends on.

1. Save the Form. Now, when that attribute shows up, the picklist will be used to populate the dropdown and the field will only be editable if all the attributes that the field depends on have values.


## Static picklists
Static picklists can be configured in either HPI or OpenContent.  

### HPI Static Picklists
In the HPI Admin's Picklist Config section, adminstrators can configure "Simple" picklists.  A simple picklist is a list of labels and values.  Each picklist can be ordered at will by the HPI administrator and can have a default value.

Note - HPI Static picklists should **not** be used for picklists that have many (20+) rows or that can cascade from other picklists. 

### OpenContent Static Picklists
OC's picklist parsing can interpret static picklists successfully. So you can currently configure static picklists in the same location as the other picklists (in project-bean-config.xml, see above documentation for more info).  Current implementation supports a mixture of values and labels. Simply separate values and labels with a ",", and separate separate picklist entries (made up of just a value, or of a value and a label) with a ";". If you want your picklist label or value to contain a "," or a ";", escape a character with "\\," or "\\;". 

Note: It is assumed that the string before the comma is the label and the string following the comma is the value. ("Item_Label,Item_Value;Item_Label_2,Item_Value_2")

Some examples of valid static picklist configurations:
* `"Indiana,IN;Illinois,IL;Ohio,OH"`
* `"Apples;Oranges;Bananas"`
* `"Short;ReeeeeaaaaaalllllllyyyyyLooooonnnggggg,RealLong"`
* `"Larry\\, Moe\\, Curly,threeStooges;Lana\\, Archer\\, Cyril,archerCharacters"`