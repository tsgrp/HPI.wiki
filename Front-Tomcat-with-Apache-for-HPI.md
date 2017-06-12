Use the Instructions below to front HPI installed on a webserver such as Tomcat with Apache.  This page assumes you're on the TSG network.  For a client environment, appropriate server values should be used.  

This page also assumes that you're deploying HPI with the following setup:

- Tomcat port 8080 - alfresco.war, share.war
- Tomcat port 9090 - hpi.war, OpenAnnotate.war, WizardAdmin.war

## Install Apache
### *Nix
Obtain installation files from https://httpd.apache.org/download.cgi

### Windows
Obtain binaries from https://www.apachelounge.com/download/ or any other [3rd party listed by Apache](https://httpd.apache.org/docs/current/platform/windows.html#down)

Install Apache to `C:\Apache\Apache2.4` (change to your desired version as appropriate).  This is referred to as `${apache.home}` below.

Note that if you download the msi installer you'll need to provide the following information:  

```    
Network Domain: tsg.office
Server Name: <COMPUTER_NAME>.tsg.office
Administrator's Email: <YOUR_TSG_EMAIL>
On Port 80 for all users should be checked
```

## Connect Apache Web Server to Alfresco Tomcat
Note, remember to replace `${apache.home}` in all steps below with the Apache installation home folder from your installation.

1. Modify httpd.conf (${apache.home}\conf\httpd.conf) to load the Virtual Hosts configuration file, and the Proxy, ProxyAJP, and Rewrite modules.  **Uncomment** the following lines:

           Include conf/extra/httpd-vhosts.conf
           LoadModule proxy_module modules/mod_proxy.so
           LoadModule proxy_ajp_module modules/mod_proxy_ajp.so
           LoadModule rewrite_module modules/mod_rewrite.so
           LoadModule proxy_http_module modules/mod_proxy_http.so

1. Modify the httpd-vhosts.conf file (${apache.home}\conf\extra\httpd-vhosts.conf).  Remove the sample virtual hosts from the file by deleting the `<VirtualHost *:80>` sections.

1. Add a new virtual host that points to the Alfresco Tomcat and Tomcat running HPI/OA/WizardAdmin by adding the following lines, making updates to server names and paths as needed:

```xml
    <VirtualHost *:80>
	    ServerName ${your-server-name}
	    ErrorLog "logs/${your-server-name}-error.log"
	    CustomLog "logs/${your-server-name}-access.log" common
	    ServerAlias ${your-server-name}

	    AllowEncodedSlashes On

	    #Optional - these two lines redirect the root URL (/) to /hpi.
	    RewriteEngine on
	    RewriteRule ^/$ /hpi [PT]
	
	    <Directory />
	        Options All
	        Order Deny,Allow
	        Allow from all
	    </Directory>

	    ProxyRequests off

	    <Proxy *>
	        Order Deny,Allow
	        Allow from all
	    </Proxy>

	    <Location />
	        Order Deny,Allow
	        Allow from all
	    </Location>

	    #Proxy alfresco requests to Alfresco Tomcat
	    ProxyPass /alfresco ajp://${your-server-name}:8009/
	    # OR, use HTTP like this:
	    # ProxyPass /alfresco http://${your-server-name}:8080/alfresco

	    #Proxy all requests for HPI
	    ProxyPass /hpi http://${your-server-name}:9090/hpi

            #Using ProxyPassReverse doesn't forward to port 9090, just keeps /hpi
            #ProxyPassReverse /hpi http://${your-server-name}:9090/hpi
        
	    #Proxy all requests for OA
	    ProxyPass /OpenAnnotate http://${your-server-name}:9090/OpenAnnotate

	    #Proxy all requests for WizardAdmin
	    ProxyPass /WizardAdmin http://${your-server-name}:9090/WizardAdmin

    </VirtualHost>
```

4. Test by hitting http://${your-server-name} and http://${your-server-name}/hpi

## Non-Alfresco setup
If you are not using Alfresco as an ECM, the above settings are a little simpler.  For example, for Documentum or HBase, you would have one tomcat (say, port 8080) that hosts:

- hpi.war
- OpenContent.war
- OpenAnnotate.war
- WizardAdmin.war

You would then configure the proxies for these four webapps, from Apache to Tomcat on 8080.  There's no need to connect Apache to a second Tomcat instance in this case.  