# Demo Model
- Customer Order: Customer Number, Customer Name, Order Number, Salesperson, Close Date, Status
- Order Document: Customer Number, Customer Name, Order Number, Tags

# Terminology / Application Sections with screenshots
Include this before training so that everyone knows the admin terminology prior to just diving in

- Search
  - Trac and Type chooser
  - QuickSearch / Saved Search
  - Attribute Search / Facets
  - Search Results
  - Group Actions
  - Advanced Search - mention, but say don't use it
- Stage
  - Stage Info
  - Folder Actions
  - Related Objects
  - Workflow Info ???? Thinking no for this one for now
  - Doc Viewer
- Dashboard
  - Tab
  - Dashlet

# ACA Admin
## Basics – Logo, Header Logo, colors
Need to find assets for the demo and include them in the pre-work zip

## Object Type Config and NMAC
- Mention NMAC, point out OA IsAnnotated, 
- Setup objects in OTC

## Simple Picklists
- Order Status: Open, Closed Won, Closed Lost

## Forms and recommended structure
- Recommended Structure
- Configure forms
  - createObjectSales
    - Name as computed (customerNum-orderNum)
    - Name as unique in repository
  - searchSales
  - viewProperties (edit existing)
    - Name as computed (customerNum-orderNum)

## Search
- Configure basic search
- at least one field "below the fold"
- skip thumbnails?
- Search results - setup indicator icons
  - Actions: Open in new tab, view properties
  - Group Actions: Open Each in new tab, Download as zip, Export to Excel, Generate Combined PDF (download only)

## Stage
- Stage Info
- Folder Actions: View Properties, View All Documents, Add Document, Folder Notes (order notes), Send Email, Export Folder
- Related Objects
  - Folder Contents
  - Related Orders
     - Other Open Orders: Match on customer number and status open
- Doc Viewer
  - Viewers
  - Additional Properties - External  Launch Toggle, Attribute to Show (top of doc)
  - Document actions: View Properties, View Versions, checkout, checkin, cancelCheckout, deleteDocument

## Trac
- Trac: Orders
- Types: Customer Order, Order Doc

## Create Sales Folder
- Go into share to show root folder (should have done this before hand)
  - Ensure permissions TODO - put permissions here
  - Mention - real system would have auto-filing rules, but for demo purposes this is fine
- Create header action

## Dashboard
- Set up "my deals" - Customer Orders where the logged in user is the salesperson
- Point to admin guide for more dashlet types