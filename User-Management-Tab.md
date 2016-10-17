# User Management Tab
The User Management tab allows for admins to create, update, and delete users in the HBase environment. The tab keeps track of certain metadata for the user, such as last login and number of failed password attempts. The tab also allows for the admin to change the password of a user. This tab also allows the configuration of a forgot password and register user functionality on the login screen. 

# OpenContent User Management
The User Management tab should be configured in the project-bean-config.xml. It is set up with a Spring Bean, as follows below.

`` <bean id="User" class="com.tsgrp.opencontent.hbase.user.HBaseUserImpl" ></bean> ``
For a more in depth look Kenmore2 overlay folder has a working example.

 