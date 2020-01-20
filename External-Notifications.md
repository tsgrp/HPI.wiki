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
When the app was clicked on, the basic information should have been loaded. It is important to note the app credentials that are here. Those are for any external connections that are needed for the app (EX: connection to Amazon Lex chatbot).
Also, at the bottom of this page there is the Display Information section. This gives the ability to customize what the particular app will look like to the user. Go ahead and customize this section now or skip to Step 3.

### Step 3: Add a Bot User
Find the submenu under **_Features_** called **_Bot Users_** and click on it. This will bring up an option to turn on and add a bot user. You can customize the display name and default username if you choose. Also, it gives the option to show that the bot user is always online. 

### Step 4: Reinstall/Install the app
If you have not installed the application, now would be a good time to do that to the particular workspace. You can do that by clicking on the **_Install App_** submenu under the **_Settings_** menu. It will also have you choose a channel for the bot to have permissions to post. This is a default channel the bot will post to if a channel is not specified within the post message API call.

### Step 5: Grab the Bot User OAuth Access Token
Click on the submenu **_OAuth & Permissions_** under the **_Features_** menu.




## MS Teams Setup