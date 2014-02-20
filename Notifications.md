## Notification Overview
Sending notifications is an easy way to alert users or users in groups about a folder or document in an arbitrary fashion. There are no predefined events that send off a notification - when enabled, the user can click the Send Notification action at any time. The user selects the user to notify, an optional due date, and can write a message in a WYSIWYG editor. Separate notifications are created for each user, and an email is sent to each user containing a link to the document or folder and the message.

Users who have received a notification can either click the link in the email received to view the item or log in to HPI to view all notifications by clicking the appropriate icon in the header of the application. They can then delete the notification.

## Configuring Your Project to Use Notifications
Notifications have been updated to use a simple Activiti workflow. To use the older Documentum method that creates contentless objects in the repository, see below.

### Activiti Configuration
Using a basic Activiti workflow is beneficial so built-in workflow functionality can be used for notifications. Due dates are built in, and future enhancements could include setting a timer on notification tasks so they expire after a predefined length of time, among other things.

1. Include the 2.activiti module in your project build.gradle.
2. Import the activiti-bean-context.xml into your project-bean-config.xml.

### Contentless Object Configuration (Documentum Only)