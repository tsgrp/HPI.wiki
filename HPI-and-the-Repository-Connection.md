Currently (as of June 2014) a single HPI instance can only connect to **one** ECM repository.  See https://github.com/tsgrp/hpi/issues/303

## Alfresco
In an Alfresco environment, this is easy.  Since OC is embedded as an Alfresco subsystem, HPI can only access the OC in that Alfresco repository.  HPI cannot connect to a separate Alfresco repository.

## Documentum
In a documentum environment, you can configure the login page with a repository dropdown.  However, since HPI only knows about one OC URL, you'll really only be able to connect to one of these repositories.  Trying to connect to any other will require a rebuild of OC.  

To see which repository is the one you should connect to, follow these steps:

1. In the deployed OC, navigate to `WEB-INF/classes`
1. Inspect the `dctm-defaults.properties` file.  Note the `dctm.dictionary.repository` value.  This is the repository OC is configured to hit.
1. Inspect the `project-placeholders.properties` file.  Note the `dctm.dictionary.repository` value.  If different than the `dctm-defaults`, this is the repo you want.
1. Inspect the `overrides-placeholders.properties` file.  Same as above - if it has a `dctm.dictionary.repository` value and it's different than above, then this is the repo you want.

Essentially, the last value you find in that order is the repo OC is configured for.  See https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files for more information on how OC configuration files work.

## Solr
N/A