When configuring the editonline action the below HPI configurations are necessary.

## HPI

1. Go to stage admin and choose trac.
1. Choose the DocViewer stage module.
1. Select "editonline" from available actions.
1. Under Additional Properties, click "Add Prop"
     * Set key to `vtiPath`
     * For Alfresco 4.x, set value to `http://localhost:7070/alfresco`
     * For Alfresco 5.x, set value to `http://localhost:8080/alfresco/aos/Sites`
1.  Save Config

## RegEdit

If you are using the version of Word 2010 or higher on windows 7 or 8 you need to edit your registry.
Modify the registry with the following keys:

1. `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\BasicAuthLevel` to have Value Data = 2 , Base = Hexadecimal and make sure the type is "REG_DWORD"

2. `HKEY_CURRENT_USER\Software\Microsoft\Office\15.0\Common\Internet\BasicAuthLevel` to have Value Data = 2 ,Base = Hexadecimal and make sure the type is "REG_DWORD"