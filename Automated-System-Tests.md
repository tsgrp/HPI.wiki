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
`.//button[@class~'btn' and @innertext='Submit']` | select the button on the path that contains the class `btn` and the given inner text

### Variables

## Tips and Tricks
TODO - write this section from existing notes
