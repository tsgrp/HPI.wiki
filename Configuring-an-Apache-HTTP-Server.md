#### Building a Directory with Grunt
Using grunt, run the following command:
     grunt distDebug --overlay=myoverlay --env=computername
This will create files in the **DIST** folder that can be placed into an directory to create a static web application.

#### Defining a Directory (Pointing to your files)
Although Apache servers can be set up in any number of ways, these instructions will assume a vanilla build from source code found at [the Apache HTTP Server Project website](http://httpd.apache.org/). In your **apache2/conf** directory, you'll find **httpd.conf** which defines the configuration for your server. This configuration file will define a default directory (**apache2/htdocs**) to place the files you found in the DIST folder after building with Grunt. You could modify this directory to specify a more obvious location such as /var/www/<directoryName>/.

#### Defining a VirtualHost (Proxying OpenContent)
Since HPI assumes that it can call /OpenContent or /alfresco with your hostname (eg. localhost/alfresco), we'll need to define a VirtualHost and set up a proxy to forward back-end calls to the correct location. This can be done in an external file (**conf/extra/http-vhosts.conf**) or directly in httpd.conf. In any case, your configuration should look something like this, replacing references to localhost with the actual location of your OC service:

```
<VirtualHost *:80>
ServerName computername
AllowEncodedSlashes On
ProxyPass /alfresco http://localhost:8080/alfresco
ProxyPassReverse /alfresco http://localhost:8080/alfresco
</VirtualHost>
```

Please note that since we're using the mod_proxy library, we'll have to enable that module; at the beginning of the httpd.conf file there will be a long list of **LoadModule** directives. Simply uncomment the proxy_module to enable proxying. You will also want to enable the rewrite_module, which we will use in the next section.

#### Rewriting Requests to index.html 

Since HPI is a single-page javascript application, our only actual HTML page is an index.html file. In order to redirect all requests to that index.html (where our javascript code then handles the routing to our pages), we'll need to use the rewrite_module.

```
<Directory "/usr/local/apache2/htdocs">
#Turn on RewriteEngine
RewriteEngine On
#Rules
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule (.*) /index.html [L]
</Directory>
```
