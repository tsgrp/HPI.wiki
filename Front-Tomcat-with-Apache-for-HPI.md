Use the Instructions below to front HPI installed on a webserver such as Tomcat with Apache.  This page assumes you're on the TSG network.  For a client environment, appropriate server values should be used.

## Install Apache 
### Windows
1. Download and Install Apache Web Server
-Follow this link to find the latest installer of version 2.2.* http://archive.apache.org/dist/httpd/binaries/win32/

  Select the -win32-x86-openssl-.msi version

  Run the installer

1. Verify the Server Information 
    
            Network Domain: tsg.office
            Server Name: <COMPUTER_NAME>.tsg.office
            Administrator's Email: <YOUR_TSG_EMAIL>
            On Port 80 for all users should be checked

1. Select Typical for Type

1. Destination Folder

           C:\Apache2.2\ (this should be used for `${apache.home}` below)

1. Click Install
1. Click Finish

## Connect Apache Web Server to Alfresco Tomcat
Note, remember to replace `${apache.home}` in all steps below with the Apache installation home folder from your installation.

1. Modify httpd.conf (${apache.home}\conf\httpd.conf) to load the Virtual Hosts configuration file, and the Proxy, ProxyAJP, and Rewrite modules.

           Uncomment the line: Include conf/extra/httpd-vshosts.conf
           Uncomment the line: LoadModule proxy_module modules/mod_proxy.so
           Uncomment the line: LoadModule proxy_ajp_module modules/mod_proxy_ajp.so
           Uncomment the line: LoadModule rewrite_module modules/mod_rewrite.so

2. Modify the httpd-vhosts.conf file (${apache.home}\conf\extra\httpd-vhosts.conf)
-Remove the sample virtual hosts from the file by deleting the following lines:

        <VirtualHost *:80>
            ServerAdmin webmaster@dummy-host.tsg.office
            DocumentRoot "${apache.home}/docs/dummy-host.tsg.office"
            ServerName dummy-host.tsg.office
            ServerAlias www.dummy-host.tsg.office
            ErrorLog "logs/dummy-host.tsg.office-error.log"
            CustomLog "logs/dummy-host.tsg.office-access.log" common
        </VirtualHost>

        <VirtualHost *:80>
            ServerAdmin webmaster@dummy-host2.tsg.office
            DocumentRoot "${apache.home}/docs/dummy-host2.tsg.office"
            ServerName dummy-host2.tsg.office
            ErrorLog "logs/dummy-host2.tsg.office-error.log"
            CustomLog "logs/dummy-host2.tsg.office-access.log" common
        </VirtualHost>

3. Add a new virtual host that points to the Alfresco Tomcat AJP connector by adding the following lines, making updates to server names and paths as needed:

        <VirtualHost *:80>
	    ServerName <COMPUTER_NAME>
	    ErrorLog "logs/<COMPUTER_NAME>-error.log"
	    CustomLog "logs/<COMPUTER_NAME>-access.log" common
	    ServerAlias <COMPUTER_NAME>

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

        #Proxy all requests to Alfresco Tomcat

        ProxyPass / ajp://myserver:8009/

</VirtualHost>

4. Test by hitting http://myserver