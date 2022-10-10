# This page is being moved to the alfresco documentation

ACA allows users to collaborate within the interface by utilizing tools like zoom and teams. You can configure these integrations so that users are able to start a teams or zoom call from within the stage view. 

## Configuration Steps
The stage collaboration features are configured in the ACA admin. 
Under the Application configuration, find the Collaboration Setting section: 
![image](https://user-images.githubusercontent.com/6698400/192580511-c190b92a-124f-4257-8060-dbec1ab4b78e.png)
Here you will have the option to turn on zoom or teams integrations, or both. 
This area holds the high level configurations for these integrations. 


### Application Config
1. Set the collaboration url. These collaboration features require the AEV socket server to be installed. If you installed the defaults according to the installation guide then the socket server will be running on port 3000. Update the url to have the correct host and port. ex: https://edge2.tsgrp.com:3000 or http://localhost:3000


2. Enable Zoom integration if desired by toggling the switch to on
> * Once toggled on you will be prompted for a Client Id and authentication endpoint
> * TODO - still need to document zoom connection information

3. Enable Teams integration if desired by toggling the switch to on
> * Once toggled on you will be prompted for a Client Id and authentication endpoint
> * For the client Id, if you already have an azure account setup with your application registered then go ahead and all the clientId and auth url from that account. If you need to set it up still, see the _**Registering Your Application and Configuring its Settings in Azure AD**_ section below. 

### Stage Config
Now that the collaboration connection details are configured, we need to enable it for the individual stage configurations. 

To do so, in the ACA admin interface, navigate to the Stage configuration you wish to enable collaboration for. Select the Stage Info section of the config in the dropdown. Then navigate to the Collaboration Settings section of this config. Flip the switch to enable overall collaboration then choose to enable zoom, teams, or both via the individual toggles. 

![image](https://user-images.githubusercontent.com/6698400/192585745-edb26b64-98c5-4114-8da6-7f095e9d8b3c.png)

### OpenContent Config
The final piece is to configure the teams integration information that Open Content requires. To do so, add the following properties to your `opencontent-override-placeholders.properties`

**Required by both zoom and teams collaborations**

> annotation.collabEndpoint= {endpoint to the collaboration server ex: http://localhost:3000}

**Required by teams collaboration**

> teams.redirectURL= {opencontent endpoint to redirect teams to ex: http://localhost:8080/alfresco/OpenContent/annotation/teamsAuth}

> teams.clientId= {client id from teams marketplace}

> teams.clientSecret= {client secret from teams marketplace}

**Required by zoom collaboration**

> zoom.redirectURL= {opencontent endpoint to redirect teams to ex: http://localhost:8080/alfresco/OpenContent/annotation/zoomAuth}

> zoom.clientID= {client id from zoom marketplace}

> zoom.clientKey= {client secret from zoom marketplace}

> zoom.jwtTokenExpiration= {The time in seconds until the jwtToken expires}

> zoom.recordMeetings={Flag of whether we should auto-record meetings or not}

> zoom.createMeetingRecordingObject={Flag of whether we should create a related object for the meeting and fetch a meeting recording once it's done}

## Registering Your Application and Configuring its Settings in Azure AD
1. Sign in to the **Azure Portal**
2. If your account gives you access to more than one tenant, select your account in the upper right hand corner. Set your portal session to the Azure AD tenant that you want.
3. Search for and select **Azure Active Directory**. Under Manage, select **App Registrations** and then click **New registration**.
4. When the **Register an application** page appears, enter your application’s registration information:
     * **Name**: any name you want
     * **Supported Account Types**: Select **Accounts in any organizational directory**
     * **Redirect URI**: Choose **Web** and fill out the url of the path to your OpenContent plus the Teams endpoint name. `ex: http://localhost:8080/alfresco/OpenContent/annotation/teamsAuth`
5. When finished, click **Register** and you will be taken to the Overview display. Copy and save the **Application (client) ID** so you can use it in the ACA configuration.
6. Go to **Certificates & secrets** and create a new client secret. Copy and save this secret because you will need it to use as an injectable in OC.
7. Go to **API Permissions**
     * You should already have the **User.Read** permission. Keep it.
     * Select **Add a permission**. 
     * Navigate to **Microsoft Graph** -> **Delegated Permissions** -> **OnlineMeetings** -> Select and add the **OnlineMeetings.ReadWrite** permission

