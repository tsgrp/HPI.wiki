# Chrome Freezing during Action?
This has been seen when javascript code gets stuck in an infinite loop. Breakpoint and follow the code path to discover where this is happening. 

 **Found when**: Clicking on a result in search creates an infinite loop if there is a Recent Objects Dashlet configured but no folder types in OTC for the dashlet to utilize. 
 
 **Further Questions?** Ask Bradley W.

# Peer not authenticated when building Alfresco?
 Solution found here: http://stackoverflow.com/questions/22887829/peer-not-authenticated-while-importing-gradle-project-in-eclipse

 **Found when**: This has been seen when building the Alfresco Gradle Amp Plugin.. 
 
 **Further Questions?** Ask Bradley W.

# Full Page Reload when running Unit Tests?
**Solution:** 


console.profile('cause of reload');

window.addEventListener('beforeunload', function() {
    console.profileEnd('cause of reload');
    debugger;
});

If the reload you're looking for happens, you should be taken to the "Sources" view of Chrome Devtools with the app paused at the debugger line.

1. Add the above code to the bottom of mockjquery.js ,and run your unit tests in localhost:9876 with your debugger open.
2.  Navigate to "Profiles" tab and choose the "Charts" view.
3.  Command+F and search for "location".
4.  Use the up and down arrows in the search box to jump to the last occuring matches for that phrase.
5.  Hit enter in the search field to jump to the match.
6.  Look back through the call stack for code you recognise.

 **Found when**: Unit tests are failing.
 
 **Further Questions?** Ask Bradley W.

# Cannot create JDBC class of '' for connect URL 'null'?
This has been seen starting up an Alfresco instance. This error usually means that the build.gradle file used to build this project defines a version different from the one you are using.

 **Found when**: Kicking off Alfresco, during the core of Alfresco startup.
 
 **Further Questions?** Ask Rene S.

# Unable to reach any page but login on a Documentum HPI project?
This has been seen after starting up a Documentum project and hitting the HPI login page, failing to successfully log in with a validated user. No stack trace is available on the tomcat logs and no pertinent console errors show up.

 **Found when**: Attempting to log into HPI when using a Documentum based project.
 
 **Solutions**:
 * The app.root variable isn't being set properly in the HPI config.js file.
 
 **Further Questions?** Ask Rene S.