# Configuring Single Sign On (SSO)

### SSO settings

Example configuration file below. This file lives at ```TOMCAT_HOME/shared/classes/hpi-overrides.properties```. 
If one doesn't exist already, place one there and make sure the [previous step of adding the shared/classes directory to the classpath](https://github.com/tsgrp/OpenContent/wiki/External-Properties) was done.

```bash
enableSSO=true
# Boolean to enable or disable faking out the SSO user (this should only ever be true in development!!!!)
fakeSSO=true
# SSO user
superuser=admin
#SSO password (encrypted with the TSG encrypter)
password=TcxuC94SS50+6JJsheoszg==
docbase=
rootPath=
ocURL=http://localhost/alfresco/OpenContent
ssoEndpoint=/authentication/newSession

# Indicates whether or not SiteMinder is used for SSO
isSSOSiteminder=false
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

metadata.file=aais_hpi_metadata.xml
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
