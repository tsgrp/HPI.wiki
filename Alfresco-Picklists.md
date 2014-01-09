This page details how to set up picklists for Alfresco. NOTE: To set up static picklists, head to the bottom of this page.

## ProjectPicklists Bean Set-up

project-bean-config.xml - This is the file where you will create your picklists. This should be the only file you need to alter to make your picklists work. Picklists will be stored as a map in OC, read in from a spring bean. The key will be the name of the picklist and the value will be the query with additional parameters to get the picklist labels/values from alfresco. First, create your bean as below (the bean id, class, and property name must match this for your picklist bean to be picked up):
```
<bean id="ProjectPicklists" class="org.springframework.beans.factory.config.MapFactoryBean">
    <property name="sourceMap">
        <map>
        </map>
    </property>
</bean>
```
## Map Entries

Now that you have your map bean set up, it is time to add entries. The key will be the name of the picklist that will show up in Admin when you want to use it for a dropdown. It can be whatever you want, but the names must be unique. The value for each entry will be the query and parameters necessary to get the values/labels.

### How To Set-Up Your Entries

Basic set-up for all entries should be in the following format:

`lucene|labelColumn,valueColumn|query|sortAttr`

In the above setup there are four parts:

1. The language to use for searching - currently **only lucene queries** are supported.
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

## HPI Admin Set-up

1. If it hasn't been created yet, you will need to create your picklist config by clicking 'Create Config'.

2. In the dropdown, choose 'OpenContent'. You should now see a dropdown appear with the name of the keys in your 'ProjectPicklists' bean you created. 

3. Pick the picklist you want to use and give it a name. Click 'Add'. It should be added to the list of picklists. 

4. Select a picklist in the list and you can see all the possible values for the picklist and you can choose a value in the list to be the default for the input that the picklist is used for. Delete the picklist by clicking the x next to the name of the picklist (below the list of picklists) after selecting it.

5. When finished configuring your picklists, click 'Save Config' to save the changes.

6. In the Object Type Config, click the 'Edit Attributes' button. Change the 'Control Type' of the desired attribute to a picklist-enabled control (dropdown, autocomplete, etc). You will see a dropdown of possible picklists.

7. Save the OTC. Now, when that attribute shows up, the picklist will be used to populate the dropdown.

## Static picklists
You can configure static picklists in the same location as the other picklists (in project-bean-config.xml, see above documentation for more info). Note that the current static picklist implementation is not a long term solution. Current implementation supports a mixture of values and labels. Simply separate values and labels with a ",", and separate separate picklist entries (made up of just a value, or of a value and a label) with a ";". If you want your picklist label or value to contain a "," or a ";", escape a character with "\\," or "\\;". 

Note: It is assumed that the string before the comma is the label and the string following the comma is the value. ("Item_Label,Item_Value;Item_Label_2,Item_Value_2")

Some examples of valid static picklist configurations:
* `"Indiana,IN;Illinois,IL;Ohio,OH"`
* `"Apples;Oranges;Bananas"`
* `"Short;ReeeeeaaaaaalllllllyyyyyLooooonnnggggg,RealLong"`
* `"Larry\\, Moe\\, Curly,threeStooges;Lana\\, Archer\\, Cyril,archerCharacters"`