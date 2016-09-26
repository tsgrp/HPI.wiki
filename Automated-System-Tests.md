HPI utilizes a tool called [Ranorex](http://www.ranorex.com/) for automated system testing.  This page describes our setup and gives some tips with working with Ranorex.

## HPI Automated System Test Setup

### Test Cases
The following test cases exist (As of October 2016) in HPI's system test case suite:

Test Case | Chrome | Firefox | IE11 | IE9
--- | --- | --- | --- | ---
Login and Logout | X | X | X | X
Dashboard | X | X | X | X
Search | X | X | X | X
Collections | X | X | X | X
Insurance Solution | X | X | X | --
Flash Bulk Import | -- | -- | -- | X

**Notes** 

Search Test Case Includes
- Full Text Search
- Attribute Search
- Saved Search

Insurance Solution Test Case Includes
  - Create New Folder
  - View and Update Folder Properties
  - Folder Notes
  - Add Document (Single)
  - Add Email with Attachments (Bulk Import)
  - Create Doc from Template
  - View Document

### Test Schedule
- Modern Browsers: Tests run every Monday at 7pm against edge1 and edge2
- IE9: Tests run every Tuesday at 7pm against edge1 and edge2

## Writing System Tests

### Ranorex Studio
Write unit tests using Ranorex Studio.  Note - as of Oct 2016, only one person can have this application open at a time.  Each test project is broken up into these parts:

- Test Suite (top level)
  - Test Cases
    - Sub Test Cases (not currently used in HPI tests)
    - Recording Modules

Recording modules can be reused across test cases, so be sure to break down smaller modules so they can be reused.  As a convention if a module is testing something, prefix it with `Test`.  For example, see the following example modules:

1. LoginAsConsumer
1. NavigateToSearch
1. TestAttributeSearch
1. Logout

The first two modules can be reused across many different test cases. 

### Selecting Page Elements - RanoreXPath
Ranorex uses an xPath like query language called RanoreXPath to target elements on the page.  Some documentation:

http://www.ranorex.com/support/user-guide-20/ranorexpath.html

http://www.ranorex.com/blog/ranorexpath-tips-and-tricks/

- If you start the xPath with a `/`, you're saying to start at the root element.  Generally you don't want to do this
- If you start the xPath with `.//`, you're saying to look anywhere on the page.  That's generally what you want.
- If you want to search anywhere below a given element, use `//`.  For example: `.//form//span` says to look for a `<form>` tag on the page, then look for `<span>` anywhere underneath at any level.
- Think of the section in the `[...]` as a where clause.  Almost all paths will use this.
  - Select on ids like this: `[#'myElementId']` or `[@id='myElementId']`
  - Select on any other attribute like this: `[@class='hidden']`
  - Use `~` for contains (it's actually regex).


Example Path | Description
--- | ---
`.//div[#'attributeSearch'] | Find the div on the page with the given ID
`.//div[@class='myClass'] | find the div on the page where the class attribute is set to the given value.  Note that there can be more than one.  The first is selected.
`.//div[#'actionButtons']//button[@innertext='Click Here']` | Inspect the children of the actionButtons div. Look for a child button with the given inner text.  Note that `@text` inspects the text attribute, whereas `@innertext` looks at any text contained in the element.
`.//div[@class~'primary']` | Select the div on the page that contains the given class
`.//button[@class~'btn' and @innertext='Submit']` | select the button on the page that contains the class `btn` and the given inner text

### Variables
Variables allow you to run test cases more than once using a different set of variables.  Consider this simple variables set:

Domain | Browser
--- | ---
edge1.tsgrp.com | IE
edge2.tsgrp.com | IE
edge1.tsgrp.com | Chrome
edge2.tsgrp.com | Chrome

The above setup would instruct the test to run four times - edge1 and edge2 with IE, and then edge1 and edge2 with Chrome.  

Most of the time, your test cases will want to use all rows in the variable set.  However, you can specify a range of rows for the Test Case to use.  For example, perhaps there's a test case where the functionality only works on edge2.  In this case, you'd set up the test case to only use rows 2 and 4.

## Tips and Tricks
Here are some good tips that we've run across while working with Ranorex.  Keep this section up to date with anything new we learn.

### Button Tags
Say you setup an xPath like this in the element repository: `.//form[#'myForm']//button[#'submitBtn']`.  For some reason, Ranorex takes that `button` path element to mean a UI button (ex: button on the chrome browser itself), not something on the web page.  It'll look ok to you, but the test won't actually be able to click the button.  There are two ways to get around this:

1. Copy an existing button element that is set up correctly.  Modify the xPath as needed.
1. Use the Track feature to select your button.  I've had off and on success with this - sometimes it creates the button correctly, sometimes it doesn't.

You'll know it created correctly when the icon next to the path looks like tags (`< >`) rather than an actual button.  If your test is failing because it can't click on a button, this is the first thing to check.

### Timing
Since HPI is a JavaScript application, timing can be an issue.  There are two ways to work around these:

#### Wait for Loading Backdrop to Disappear
Note - this is the preferred approach

Often when you execute something in HPI that goes out to the server, the loading backdrop appears to let the user know that HPI is waiting for the server to respond.  In this case, we want Ranorex to wait too.  To do this, set up a 'Wait For' step.  You'll want to wait for the loading backdrop element to NOT exist.

Often, the element that Ranorex has in it's next step is actually on the page, but isn't clickable because the loading backdrop is up.  If you don't wait for the backdrop to go away, Ranorex will click the element, but the click won't actually trigger anything because it just clicked over the backdrop.  The test then fails because it's expecting to go to the next step and inspect whatever was supposed to happen after the click.

#### Add in a Delay
If the loading backdrop isn't available, the only other recourse is to put in a delay step.  This step will tell Ranorex to wait for a certain amount of time before moving on.  It's recommended to make this duration a variable rather than hardcoding it into the test step.

Putting in a delay is sometimes unavoidable.  For example, it may be necessary to wait for Solr Eventual Consistency when using an Alfresco repository.

### Mouse Clicks
To click a button, you should just be able to add a step that says "Mouse Left Click on the center of element XYZ".  However, I have seen issues with this, _especially_ with IE9.  I'm not sure why, but intermittently it will think it was clicking the button during the test, but it actually wasn't.  To fix the issue, I simply add a "Move" step before.  For example:

1. Move the mouse to the center of element XYZ
1. Mouse Left click on the center of element XYZ

This seems to fix up the issues in IE9.  Going forward, especially if we drop support for IE9 and remove IE9 from the automated system tests, we should revisit needing the move step.

TODO - finish here