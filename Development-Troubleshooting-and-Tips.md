# Chrome Freezing during Action?
This has been seen when javascript code gets stuck in an infinite loop. Breakpoint and follow the code path to discover where this is happening. 

 **Found when**: Clicking on a result in search creates an infinite loop if there is a Recent Objects Dashlet configured but no folder types in OTC for the dashlet to utilize. 
 
 **Further Questions?** Ask Bradley W.

# Peer not authenticated when building Alfresco?
 Solution found here: http://stackoverflow.com/questions/22887829/peer-not-authenticated-while-importing-gradle-project-in-eclipse

 **Found when**: This has been seen when building the Alfresco Gradle Amp Plugin.. 
 
 **Further Questions?** Ask Bradley W.

# Full Page Reload when running Unit Tests?
 Solution: 

1. Add the following code to the bottom of mockjquery.js ,and run your unit tests in localhost:9876 with your debugger open.

console.profile('cause of reload');

window.addEventListener('beforeunload', function() {
    console.profileEnd('cause of reload');
    debugger;
});

If the reload you're looking for happens, you should be taken to the "Sources" view of Chrome Devtools with the app paused at the debugger line.
1. 2.  Navigate to "Profiles" tab and choose the "Charts" view.
1. 3.  Command+F and search for "location".
1. 4.  Use the up and down arrows in the search box to jump to the last occuring matches for that phrase.
1. 5.  Hit enter in the search field to jump to the match.
1. 6.  Look back through the call stack for code you recognise.

 **Found when**: Unit tests are failing.
 
 **Further Questions?** Ask Bradley W.
