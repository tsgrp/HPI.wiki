TSG has two demo servers to use:

- Release - [http://release1.tsgrp.com](http://release1.tsgrp.com)
- Edge - [http://edge1.tsgrp.com] (http://edge1.tsgrp.com)

The Release server is built on demand against trunk as of Dec 2013, but eventually it will be pinned to the latest release tag.  The Edge server is re-built nightly from trunk.

### Out of the Box Demos
Please keep the configs located at /hpi/configs pristine, especially in the release environment.  This means that **No client specific objects types or other HPI configs** should be placed here.  

### Client Demos
If you have a client demo, it's completely fine to use the release or edge environment provided that you are not adding any code to the application.  Your demo must be config-only.  If you need to update code to fake out a feature for a demo, use a different environment.

Client demo configs should be in /hpi/*my-client-demo*

To create your configs, follow these steps:

1. Login to Webtop or DA on demos2.tsgrp.com as an hpi_administrator
1. Navigate to /hpi and create a folder for your demo.  For example 'myclient-demo'.
1. Navigate to /hpi/configs and select all folders.
1. Choose Edit -> Add to Clipboard
1. Navigate to /hpi/myclient-demo
1. Choose Edit -> **Copy Here**.  If you accidentally move the configs rather than copy, immediately move them back to /hpi/configs and try again.

Now, in the HPI admin, switch OC's config directory to /hpi/my-client-demo and configure your demo!  After your demo is complete, please switch the config directory back to /hpi/configs.  Note that the Edge environment will do this automatically every night.
