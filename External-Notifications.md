External notifications are under development with the 3.4 release.  We are targeting basic workflow task notification support on both Slack and MS Teams to start.

## OC Setup
By default External Notifications are off by default.  To turn this on, set the following OC properties within your override properties file.

```properties
send.external.notifications=true
```

## Slack Setup
### Step 1: Navigate to https://api.slack.com and sign in
Click on the tab **_Your Apps_** in the top right corner. If you have not created an app yet, then hit the **_Create New App_** button. Give it a name and select the workspace where you want the application to live. If you already have an app created, then click on it.

### Step 2: Customize app Display Information (optional)
When the app was clicked on, the basic information should have been loaded. At the bottom of this page there is the Display Information section. This gives the ability to customize what the particular app will look like to the user. Go ahead and customize this section now or skip to Step 3.

### Step 3: Add a Bot User
Find the submenu under **_Features_** called **_Bot Users_** and click on it. This will bring up an option to turn on and add a bot user. You can customize the display name and default username if you choose. Also, it gives the option to show that the bot user is always online. 

### Step 4: Reinstall/Install the app
If you have not installed the application, now would be a good time to do that to the particular workspace. You can do that by clicking on the **_Install App_** submenu under the **_Settings_** menu. It will also have you choose a channel for the bot to have permissions to post. This is a default channel the bot will post to if a channel is not specified within the post message API call.

### Step 5: Set up the app's scopes
OAuth scopes let you specify exactly how your app needs to access a Slack user's account. Different Slack API calls require different scope permissions. The scope permissions that you need to add are the following: `channels:read, chat:write:bot, users:read, users:read:email`. Once adding these, it will need you to reinstall your app.

### Step 6: Grab the Bot User OAuth Access Token
Click on the submenu **_OAuth & Permissions_** under the **_Features_** menu. You should be able to see a **_Bot User OAuth Access Token_**. This will be needed to override the `slack.auth.token` property value.

### Step 7: Override the properties listed above
Now that we have the bot user set up, you can now successfully override the properties to get Slack external notifications connected. In your environment's overlay folder, find or create the override-placeholders.properties file. If you need more information about overlay folder in OC follow the steps in this link https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent#configure-your-build-environment. Put the properties `send.external.notifications=true` and `slack.auth.token=xxxx-yourAuthToken`. Re-build OC and the slack external notification connection should be all set up!

## MS Teams Setup
### Step 1: Navigate to https://portal.azure.com/ and sign in
In the search bar, search for **_App Registrations_**. Click on the **_New registration_** plus button in the top left corner of the view.

### Step 2: Register the application (API)
Fill out the name field with whatever name you want to give this application. Then, fill out who can use this application or access this API. This will depend on use-cases, but typically should be restricted to Single tenant (the company org account EX: tsgrplab). Leave the Redirect URI empty, this will not be used for our external notification API.

### Step 3: App Overview
The **_Overview_** tab should showing right now. Some important variables to note here are the **Application (client) ID** and the **Directory (tenant) ID**. Take note of these two variables, they will be used below.

### Step 4: API Permissions
The **_Overview_** tab should showing right now. Some important variables to note here are the **Application (client) ID** and the **Directory (tenant) ID**. Take note of these two variables, they will be used below.

