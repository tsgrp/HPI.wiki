# OpenAdmin SQL
For monitoring migrations or ongoing, asynchronous jobs on large datasets, it is often more helpful to bypass the Alfresco API and instead run these queries directly against the repository's database. The actual database implementation does not matter so long as it is a SQL-compliant(and not db-specific-compliant) query, but this console is only intended - and only supports - read only SELECT queries. Note that attempting to use other queries will error.

## Setup to Use the Console
The first point of setup is defining the following in your project bean config:
```xml
        <bean id="ocSqlManager" class="com.tsgrp.opencontent.alfresco.query.OCSQLDbQueryManager">
    	        <property name="databasePool" ref="sqlConnector"/>
        </bean>
	<bean id="sqlConnector" class="org.apache.commons.dbcp.BasicDataSource">
		<property name="driverClassName" value="${query.alfresco.sql.passthrough.jdbc.driver}"/>
		<property name="url" value="${query.alfresco.sql.passthrough.db.url}"/>
		<property name="username" value="${query.alfresco.sql.passthrough.username}"/>
		<property name="password" value="${query.alfresco.sql.passthrough.password}"/>
	</bean>
```

Ensure that the URL and driver class name match the database you want the Query console to use, and that a **read only** user's credentials are provided for the username and password.

Within OC, this then enables the Query Impl to have a direct line against the database, vs. having to use a repository API. 

Next, in your OCMS configuration, add the following configuration to your `app` object:

```javascript
	"modules/hpiadmin/adminsearchtool/adminsearchtool" : {
	passthroughQueryEnabled: true,
}
```

This communicates to OCMS that it should render the front-end portion of the console for users with access to OpenAdmin.

At this point, the Query Console should be usable. 
