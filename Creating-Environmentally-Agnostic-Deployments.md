# Creating an environmentally agnostic Deployments

## HPI
When building HPI as a WAR file, the war file is environmentally agnostic by default.  When you are building HPI, simply set your environment to something like below.  This example is for Alfresco, but it's a similar setup for Documentum or HBase (just change your `context` and `restServiceContext`):

```json
{
	"context": "/alfresco",
	"restServiceContext": "/OpenContent",
	"configOverride": {
		"config": {
			"app": {
				"root": "/hpi/"
			}
		}
	}
}
```

Some notes:

1. DO NOT set the `host` and `port` properties.  These are only needed for development when running HPI through grunt.  If you are creating separate environments simply to update these two properties for `hpi.war` builds, you are wasting time.  Just ignore them!
1. If you are using OpenAnnotate, the OpenAnnotate URL must be located on the same server and port as HPI.  If this is not the case, then at the current time (Jan 2017), you must generate a new war file per environment.  It is recommended to run HPI and OA on the same server and port.

## OpenContent
See: https://github.com/tsgrp/OpenContent/wiki/External-Properties