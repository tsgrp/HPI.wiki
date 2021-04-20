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
## App Config – Logo, Header Logo, colors
TODO - use Cox or find Acme?  Need to include them in the pre-work zip

- Choose appropriate images, 
- Color updates
  - Primary buttons - light blue
  - Navigation bar item text - Use eyedropper to pull Cox blue
- save OTC
  - Mention - CSS changes are aggressively cached.  Will likely need to hard refresh, may need to logout / clear cache as well.
- Show updates - go to dashboard and hard refresh

- Icon chooser
  - Show changing collections - glyphicons basic set

Other items to mention:
- Default Path
- Timezone (talk through how this works)
- Date / Time Format
- Custom links

## Object Type Config and NMAC
- Mention NMAC, point out OA IsAnnotated
- OTC
  - Add type: SalesDemo Order, SalesDemo Order Doc
  - Label: Customer Order
    - Container: True
  - Label: Order Document
    - NMAC - add OA Annotated
    - Change "Folder Tags" label to "Category"
- Save


## Simple Picklists
- Order Status (orderStatuses): Open, Closed Won, Closed Lost
  - leave top option empty
- show how you can click/drag to rearrange order
- Talk about `default` checkbox
- Order Doc Categories (orderDocCategories): Agreements, Correspondence, Order Checklist, Purchase Order, Quote, Reports, Supporting

## Forms and recommended structure

- createObjectSales
  - Customer Order
    - Attrs: Name, Customer Number, Customer Name, Order Number, Order Status, Salesperson, Close date
    - Close date - could see this _not_ existing on this form.  I.e. - can you create a order that's already closed in this system?
    - Required Fields: All except salesperson and close date
    - Mention repeating column.  If field isn't actually manually, only one will be saved
    - Name as computed (customerNum-orderNum), required
    - Show Rules and External Rules
    - Name as unique in repository
    - Order status -  Autocomplete - orderStatuses
    - Salesperson - Autocomplete - allUsers
    - Close Date - datebox - talk through date options, but don't set (for this system, it's ok to create an order in the past)
  - Order Doc
    - Attrs: Name, Customer Number, Customer Name, Order Number, Category
    - All fields required
    - Tags - autoComplete - orderDocCategories
- searchSales
  - Customer Order
    - Attrs: Order Number, Order Status, Customer Name, Customer Number, Salesperson, Close Date
    - Move Attrs to Secondary: Salesperson, Close Date, Customer Number
    - Mention - "editable" and "required" checkboxes have no meaning for search forms
    - Salesperson - autocomplete - allUsers
    - Order Status - autocomplete - orderStatuses
    - Close Date - Proximity Date - explain difference between date box and prox date in search
  - Order Doc
    - Attrs: Name, Customer Name, Customer Number, OrderNumber, Category, Modified Date
    - Move attrs to secondary: Customer Number, Modified Date
    - Category - autocomplete - orderDocCategories
    - Modified Date - Date Box
- viewProperties (edit existing)
  - Customer Order
    - Attrs: Name, Customer Number, Customer Name, Order Number, Order Status, Salesperson, Close date, Created Date, Modified Date
    - Required Fields: All except salesperson and close date
    - Name as computed (customerNum-orderNum), required
    - Name as unique in repository
    - Order status -  Autocomplete - orderStatuses
    - Salesperson - Autocomplete - allUsers
    - Close Date - datebox - talk through date options, but dont' set (for this system, it's ok to create an order in the past)
    - Created Date / Modified Date - Date Time Box - Cannot make editable - these are read-only at the ACS level
  - Order Doc
    - Attrs: Name, Customer Number, Customer Name, Order Number, Category, Created Date, Modified Date
    - All fields required
    - Tags - autoComplete - orderDocCategories
    - Created Date / Modified Date - Date Time Box

## Stage
Stage Config name: customerOrder
- Config Label: Customer Order

### Stage Info
- Lable: Order Info
- Properties for current Folder - Customer Order
- Attrs: Customer Name, Order Number, Order Status, SalesPerson
- Tab Title: Order Num - Customer Name

Note - Enable Collab (this is an upcoming 3.5 feature)

### Folder Actions
Possible to group actions into multiple sections - this is rare.  Typically one section called "Folder Actions"
- Section name: Folder Actions
- Show Label: No
- Actions: View Properties, View All Documents
  - 

### Related Objects

### Doc Viewer
- Folder Actions: View Properties, View All Documents, Add Document, Folder Notes (order notes), Send Email, Export Folder
- Related Objects
  - Folder Contents
  - Related Orders
     - Other Open Orders: Match on customer number and status open
- Doc Viewer
  - Viewers
  - Additional Properties - External  Launch Toggle, Attribute to Show (top of doc)
  - Document actions: View Properties, View Versions, checkout, checkin, cancelCheckout, deleteDocument

## Create Folder Action

    
## Search
- Configure basic search
- at least one field "below the fold"
- skip thumbnails?
- Search results - setup indicator icons
  - Actions: Open in new tab, view properties
  - Group Actions: Open Each in new tab, Download as zip, Export to Excel, Generate Combined PDF (download only)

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