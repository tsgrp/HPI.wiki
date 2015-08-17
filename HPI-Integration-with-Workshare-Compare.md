# Install Workshare Compare
1. Download and install CompareService-(version).exe
1. During installing, you will be prompted to set an HTTP and TCP port. 
    * If choosing the default (8080) continue to the next section.
    * If choosing anything but the default, finish the installation then navigate to the installation directory and edit `/Workshare/Compare Service/bin/Workshare.CompareService.ServiceHost.exe.config`
        * Find the line `<serviceMetadata httpGetEnabled="true" httpGetUrl="http://localhost:8080/Comparer" />` and update your port chosen in the installation wizard.

# Setup OpenContent
1. Override the applicable applicable Workshare Compare properties (see below) in a `project-placeholders.properties` or `override-placeholders.properties` file in OC for your project.  See the `hpi-edge-alf` project for an example.

# Workshare Compare Properties
* `oc.workshare.wsdl` - The URL of the Workshare Compare service. The base is the `httpGetUrl `from the previous section with `?wsd` appended to the end. Ex. `"http://server:8781/Comparer?wsd"`
* `oc.workshare.domain` - The domain of the machine/server the Workshare Compare server is installed on.
* `oc.workshare.user`- Username to login to the machine/server the Workshare Compare server is installed on.
* `oc.workshare.password` - Password to login to the machine/server the Workshare Compare server is installed on.
* `oc.workshare.setfile` - Path the the "set file" (ex. WorkshareStandard.set) on the machine/server the Workshare Compare server is installed on **or** local machine. By default, this file is included in the classpath and can be set to `WorkshareStandard.set`
* `oc.workshare.password.encrypted` - Set whether the workshare password has been [encrypted with the TSGEncrypter] (https://github.com/tsgrp/OpenContent/wiki/Encrypting-a-Password#obtaining-a-tsg-encrypted-password). This only needs to be set if the password is encrypted.

# Configure HPI
1. In HPI Admin, update the View Versions document action to set "Compare Versions?" to yes