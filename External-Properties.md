By default Tomcat's classpath only extends to the WARs in the ```webapps``` directory. To pass the `shared/classes` and `shared/jars` directories on the classpath, add the following configuration to ```TOMCAT_HOME/conf/catalina.properties```:

```bash
#
# List of comma-separated paths defining the contents of the "shared"
# classloader. Prefixes should be used to define what is the repository type.
# Path may be relative to the CATALINA_BASE path or absolute. If left as blank,
# the "common" loader will be used as Catalina's "shared" loader.
# Examples:
#     "foo": Add this folder as a class repository
#     "foo/*.jar": Add all the JARs of the specified folder as class
#                  repositories
#     "foo/bar.jar": Add bar.jar as a class repository
# Please note that for single jars, e.g. bar.jar, you need the URL form
# starting with file:.
shared.loader=${catalina.base}/shared/classes,${catalina.base}/shared/lib/*.jar
```

As of this writing, this is configuraded around line ~76. You'll notice that Alfresco has this configured by default. That's how alfresco-global.properties is loaded onto the classpath. This is useful for configuring [Single Sign-On](https://github.com/tsgrp/HPI/wiki/Single-Sign-On) in HPI as well as OpenContent.

# Doocumentum / Hadoop

Create this file: `shared/classes/opencontent-override-placeholders.properties' and add any properties there as you would to `project-placeholders.properties`. This file wins in terms of precedence when overriding properties.

# Alfresco

Create this file: ```ALFRESCO_HOME/tomcat/shared/classes/alfresco/extension/module/com.tsgrp.opencontent/opencontent-override-placeholders.properties```

The directory matters here as we load OpenContent as a submodule of Alfresco and we want to treat the configuration files the same way.