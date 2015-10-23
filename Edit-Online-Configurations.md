When we are configuring the editonline action. We need to do the following configuration changes for it to work.

## HPI

1. Go to stage and choose the contractManagement stage config.
2. Config Name: contractManagement
   Config Label: Contract Management
3. Choose the DocViewer stage module.
4. Move "editonline" from available to selected actions.
5. It it's configurations, click "Add Prop" and set key to "vtiPath"
6. Now your value depends on the alfresco you are running.
      Alfresco 4.x - http://localhost:7070/alfresco
      Alfresco 5.x - http://localhost:8080/alfresco/aos/Sites
7.  Save Config

## RegEdit

If you are using the version of Word 2010 or higher on windows 7 or 8 you need to edit the following registers
Modifying the registry with the following keys:

1. "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\BasicAuthLevel" to have Value Data = 2 , Base = Hexadecimal  and make sure the type is a "REG_DWORD"

2. “HKEY_CURRENT_USER\Software\Microsoft\Office\15.0\Common\Internet\BasicAuthLevel” 2 to have Value Data = 2 ,Base = Hexadecimal  and make sure the type is a "REG_DWORD"


That should allow you to open up the document when you click edit online.

