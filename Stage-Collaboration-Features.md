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
> * For the client Id, if you already have a zoom account setup with your application registered then go ahead and add the clientId and auth url from that account. If you need to set it up still, see the _**Zoom Setup via Zoom MarketPlace**_ section below. 


3. Enable Teams integration if desired by toggling the switch to on
> * Once toggled on you will be prompted for a Client Id and authentication endpoint
> * For the client Id, if you already have an azure account setup with your application registered then go ahead and add the clientId and auth url from that account. If you need to set it up still, see the _**Teams Setup via Azure**_ section below. 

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

> zoom.recordMeetings={Flag of whether we should auto-record meetings or not, **This is an experimental feature. We recommend setting this to false**}

> zoom.createMeetingRecordingObject={Flag of whether we should create a related object for the meeting and fetch a meeting recording once it's done, **This is an experimental feature. We recommend setting this to false**}

## Teams Setup via Azure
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

## Zoom Setup via Zoom MarketPlace
_**NOTE: For clients, the app must be made by the _zoom owner_ that has all the users added to their zoom account. For local development you may just create one on your zoom account**_

**Creating a Zoom Application**

 Here we are creating a zoom app that will allow us to access their APIs as well as interact with users zoom accounts
1. Create an application in the zoom marketplace: https://marketplace.zoom.us/
2. Pull open the dropdown that says Develop and click build app - select the OAuth for the app type
3. Name it whatever you would like, make it an account-level app and do not publish to the Marketplace
4. Now your app has been created. A few items to note here on the first page:
     * You will need the clientID and Client Secret Key to use as injectables in OC and to fill in the application config in ACA. 
     * Then you will also need to fill out the redirect URL and whitelist URL with the url of the path to the your OpenContent plus the zoom endpoint name. 
`Ex: http://localhost:8080/alfresco/OpenContent/annotation/zoomAuth`
5. Under the scopes section of the app setup, you will want to add the following scopes:
    * meeting:write:admin
    * user:read:admin

**Adding roles for users**

 Here we are adding users to a role, so they have permission to interact with the zoom application and start calls from Alfresco Enterprise Viewer
1. Log in as the zoom owner
2. Head to the role management section: https://zoom.us/role
3. Add a role called developer
4. Go to the Role Settings section for the developer role we created in step 3 as we will need to set a few of the roles:
    * Under User and Permission Management - check view for Users(View user information)
    * Under Dashboard - check view for Meetings(View detail information of real-time and past zoom meetings and relevant participants)
    * Under Advanced Features - check edit for Zoom for Developers, Integration, and Marketplace

**What to do if my collaboration endpoint is on https**

You will need to import the SSL certificate into the truststore of the Java that is running OpenContent
1. Get your SSL certificate
    * The is the same certificate you have pointed your Collaboration Server at in the collaborationConfig.js file
2. Find the Java home for the Java which is running OpenContent
3. Find the truststore for this Java
    * If this is a JDK the default should be at `{JAVA_HOME}/jre/lib/security/cacerts`, if it is a JRE the default should be at `{JAVA_HOME}/lib/security/cacerts`
4. Import the certficate into the truststore using the java keytool command line tool
    * `{JAVA_HOME}/bin/keytool -import -trustcacerts -alias collaborationServerCertificate -file {THE_CERTIFICATE}.cer -keystore {TRUSTSTORE_LOCATION}`
    * The default password for the truststore should be `changeit`

**Optional: Setting up Meeting Recordings - EXPIREMENTAL FEATURE**

We can set up Zoom meetings to automatically start recording and create related objects for the recording. The recording is stored in the cloud where we can download it and store it on the related object if wanted. This has two configurables, one part to decide if meetings should be automatically recorded and uploaded to Zooms cloud storage, and a second part to download those recordings to a related object.

In order to automatically record the Zoom meetings and upload them to Zoom's cloud storage we need to add one injectable to OC properties.
*  zoom.recordMeetings=true
    * This controls whether meetings will be automatically recorded and uploaded to Zoom's cloud storage or not

**Optional: Setting up Meeting Recordings to save as a related object in the repo - EXPIREMENTAL FEATURE**

If you want to set up the meeting recordings to be downloaded and stored on a related object then we need to set up another Zoom app that will provide access to Zoom's API without requiring user authentication. If your account already has JWT Credentials then you can just open the existing JWT app and skip to step 4.
1. Create an application in the zoom marketplace: https://marketplace.zoom.us/
2. Pull open the dropdown that says Develop and click build app - select JWT for the app type
3. Name it whatever you would like and fill out the Company Name and Developer Contact Information
4. Go to App Credentials and take note of the API Key and API Secret to set in the injectables in step 5
5. Now we need to add 4 more injectables to the OC properties.
    * zoom.createMeetingRecordingObject=true
        * This controls whether a new object is created for a meeting recording each time a meeting is created. If this is set to true then the job GetMeetingRecordings needs to be set to true in order to actually download the meeting recordings. Otherwise an object will be created for the meeting recording but it will never get content set on it.
    * jobs.getMeetingRecordings.jwt.key = {API Key from the JWT app}
    * jobs.getMeetingRecordings.jwt.secret = {API Secret from the JWT app}
    * zoom.jwtTokenExpiration= {Number of seconds until the JWT token should expire}
        * This token is recreated for every call made to the API for a recording so this should be as small a value as possible depending on the speed of your system