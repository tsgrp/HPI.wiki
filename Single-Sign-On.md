# Configuring Single Sign On (SSO)

### SSO settings

Example configuration file below. This file lives at ```TOMCAT_HOME/shared/classes/hpi-overrides.properties```. 
If one doesn't exist already, place one there and make sure the [previous step of adding the shared/classes directory to the classpath](https://github.com/tsgrp/OpenContent/wiki/External-Properties) was done.

```bash
# NOTE - this properties file should decribe the default properties for the HPI wrapper.  Project specific settings
# should be placed in an 'hpi-overrides.properties' overlay file.
#
# SSO settings
#

# SSO Client Authentication Key (used in getSessionForUser)
clientAuthenticationKey=

# If true, SSO will be enabled
enableSSO=false

# Boolean to enable or disable faking out the SSO user (this should only ever be true in development!!!!)
fakeSSO=false

# SSO Repository (optional for some implementations)
docbase=

# OpenContent Services REST Root URL (ex: http://myserver/OpenContent/rest)
ocURL=

# Endpoint to use to connect for SSO.  Should build off of the ocURL (ex: /authentication/getSessionForUser)
ssoEndpoint=/authentication/getSessionForUser

# Indicates whether or not SiteMinder is used for SSO
isSSOSiteminder=false

# Variables that provide us the ability to override environment settings externally
appRoot=
shareUrl=
serviceUrlRoot=
openAnnotateURL=
openAnnotateVideoURL=
```

### OKTA settings

**OKTA Setup**

SSO, Recipient, Destination URLs: `http://<domain>/hpi/saml/SSO`

Audience: `http://<domain>/hpi/saml/metadata`

**HPI Properties**
```bash
oktaSSO=true
ssoEndpoint=/authentication/oktaLogin
ocURL=http://<domain>/alfresco/OpenContent
entityId=http://<domain>/hpi/saml/metadata
entityBaseURL=http://<domain>/hpi

metadata.file=metadata.xml
```
**If using SSL**
replace your `contextProvider` bean with the following
```
<bean id="contextProvider" class="org.springframework.security.saml.context.SAMLContextProviderLB">
     <property name="scheme" value="https"/>
     <property name="serverName" value="<domain>"/>
     <property name="serverPort" value="443"/>
     <property name="includeServerPortInRequestURL" value="false"/>
     <property name="contextPath" value="/hpi"/>
</bean>
```

### LDAP settings

**config-project.js**
```bash
'security': {
    authenticationMethod: "sso"
  }
```

**HPI Properties**
```bash
ocURL=http://<HOSTNAME>:<PORT>/OpenContent/rest
enableSSO=true
ssoEndpoint=/authentication/getSessionForUser
clientAuthenticationKey=<UUID>
```

**OpenContent**

Set your client authentication key to the same string as the one set in OCMS (usually a UUID):

```bash
client.authentication.key=17861aa1-ee05-418d-9bf6-2232c3e3489a
```

