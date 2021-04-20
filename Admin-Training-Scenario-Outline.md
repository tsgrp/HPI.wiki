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

## Search
- Search Config Name: customerOrder
- Config Label: Customer Order
- Form to Display: searchSales
- Quick Search - point out - want full text search on
- Disable search on wildcard characters - turn on, limit `*`
- Enable saved search, mention public saved search and group restriction option

### Attribute Search
- Enabled: Yes (would be off if you only want Advanced Search)
- Customer Order: Sort by Order Number
- Note - Search on All Versions - only applicable for controlled documents in PnP accelerator
- Order Doc: Sort by Modified Date Desc

### Search Results
- Search Result stats: On
- Object Icon: Yes
- Slickgrid options: use defaults
- Type Configurations - add both types
- Customer Order
  - Sort Repeating Attributes - checked
  - Enable Table View Reset - checked
  - Color Indicators - currently just for timeline view (a 3.5 feature)
  - Object Title - this is the field that will be clickable.  Make it Order Number.  Generally this field should be first in the table by default
  - Indicator icons - usually don't make sense on folders, more later
  - Link Resolver - explain, leave stage
  - Attrs: 
    - Default Visible:  Order Number, Customer Name, Order Status, Salesperson, Close date
    - Default Hidden: Name, Customer Number, Created Date, Modified Date
- Order Document
  - Thumbnail View - Checked
  - Sort Repeating Attributes - checked
  - Enable Table View Reset - checked
  - Object Title - Name
  - Indicator Icons - based on a value in the table, include an icon next to the "Object Title" - need to configure more before doing this
  - Attrs: 
    - Default Visible: Name, Category, Modified Date
    - Default Hidden: Customer Number, Customer Name, Order Number, Created Date, lockOwner, isAnnotated
  - Save and refresh
  - Indicator Icons
    - Add Lock/Key - adds default icons for document locked icons.  Note - may look weird.  Two "keys" due to Documentum differences - user display name is stored instead of id
    - Add Comments icon - if document is annotated
      - Icon - comments
      - Next To: Name
      - If value of `Is Annotated` `Exists`
      - Hover Text: "Document is annotated"
- Actions - Available actions on a single document in search results
  - Actions: Open in New Tab, Copy Text, View Properties
  - Explain General Action Settings
    - Label / Sub Title, Handler, Modal Size
  - Open New Tab
    - Selected Content Viewer: DocViewer 
      - Stream: Simple browser stream
      - Docviewer: will use associated stage config for the trac to figure out how to view the doc (AEV, AEV Video, etc)
  - viewProperties
    - Default settings for stage (right side action)
    - Handler: Modal
    - Everything else off
    - Submit Action View - sometimes customers use view properties to do something else (but it's actually a property update).

### Facets
- Enabled: Yes
- Add both types
- Customer Order
  - Facet on: Order Status, Sales Person, Customer Name (order determines order of attrs in the user view)
  - Predefined Views - outside the scope - used to auto-select facet categories.  Used in Claims Accelerator
- Order Doc
  - Facet on: Category, Customer Name

### Group Actions
- Add Actions: Open new tab Collection, Download as zip, Export Search Results, Advanced Combine to PDF
- Open each in new tab
  - Selected Content Viewer: DocViewer 
- Download as zip
  - Download as with Tags: Yes - will automatically create category folders within the zip
  - PDF Renditions: Yes
- Export Search Results
  - Export visible and hidden: yes
  - Stage URL - No, but explain
- Combine PDF
  - Tableview columns: Order Document
  - Allow user to choose pages: Yes

## Stage
- Stage Config name: customerOrder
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