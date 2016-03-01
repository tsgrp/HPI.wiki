# Configuring Single Sign On (SSO)

### SSO settings

Example configuration file below. This file lives at ```TOMCAT_HOME/shared/classes/hpi-overrides.properties```. 
If one doesn't exist already, place one there and make sure the previous step of adding the shared/classes directory to the classpath was done: [configuring external properties](https://github.com/tsgrp/HPI/wiki/External-Properties).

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
