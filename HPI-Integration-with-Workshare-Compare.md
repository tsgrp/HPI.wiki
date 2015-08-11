# Install Workshare Compare
1. Download and install CompareService-(version).exe
1. During installing, you will be prompted to set an HTTP and TCP port. 
    * If choosing the default (8080) continue to the next section.
    * If choosing anything but the default, finish the installation then navigate to the installation directory and edit `/Workshare/Compare Service/bin/Workshare.CompareService.ServiceHost.exe.config`
        * Find the line `<serviceMetadata httpGetEnabled="true" httpGetUrl="http://localhost:8080/Comparer" />` and update your port chosen in the installation wizard.

# Setup OpenContent
1. In `WorkshareConstants.java` there are five constants that need to be updated. This is done by gradle in a pre-compilation task, substituting build variables. The five variables to set in your build-<env>.properties file are below.
    1. workshareWsdlUrl - The URL of the Workshare Compare service. The base is the `httpGetUrl `from the previous section with `?wsd` appended to the end. Ex. `"http://server:8781/Comparer?wsd"`
    1. workshareDomain - The domain of the machine/server the Workshare Compare server is installed on.
    1. workshareUsername - Username to login to the machine/server the Workshare Compare server is installed on.
    1. worksharePassword - Password to login to the machine/server the Workshare Compare server is installed on.
    1. workshareSetFilePath - Path the the "set file" (ex. Standard.set) on the machine/server the Workshare Compare server is installed on **or** local machine.
1. Additionally, there is a property to update if the workshare password has been [encrypted with the TSGEncrypter] (https://github.com/tsgrp/OpenContent/wiki/Encrypting-a-Password#obtaining-a-tsg-encrypted-password). In override-placeholders.properties set `oc.workshare.password.encrypted=true`

# Configure HPI
1. In HPI Admin, update the View Versions document action to set "Compare Versions?" to yes