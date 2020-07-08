# React
## State

# React Bootstrap
## Tabs
## Modals
### Rename Tab Modal
Allows user to rename current tab name
### Delete Tab Warning Modal
Ensures that user does not accidentally delete a tab. Cannot delete tab on 'Enter' (extra precaution)

# Handsontable API
## Height and Width resizing 
### Constraints
Handsontable API required a parent container with fixed height and width. It was impossible to set a fixed height and width since Flexcel pro hasto be resizable and responsive. 
### Workaround
`setFlowHeightAndWidth()`:
This methods utilizes the height of the FlowNavigation.js and the Tab Navigation to determine the height of the Handsontable flow, giving it a fixed height and width. There are document listeners `onLoad()` and `onResize()` that execute this method
# Document Event Listeners 
## On Load
## On Resize
## Keydown Events