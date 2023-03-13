#  Components functionality

#### inline-input-base.tsx
    
The base component to show text box contains functions:

•	**renderDisplayMode**- Renders the Text for display

<img width="125" alt="image" src="https://user-images.githubusercontent.com/62999161/224811218-f2fc1ef2-bfcb-4c38-8184-08ceca9e3ab2.png">


•	**renderDisplayMode**- Renders the Text for edit

<img width="154" alt="image" src="https://user-images.githubusercontent.com/62999161/224811334-3fe81dbd-47e4-4010-bcf0-b6180b14b366.png">


## Main Screen

#### main-screen.tsx

Renders the entire application


### Content

#### psi-action-bar.tsx

In charge for this psi name and for the actions button
<img width="1779" alt="image" src="https://user-images.githubusercontent.com/62999161/224811849-c8296276-8615-4312-bf3a-38034d4c2006.png">


#### psi-actions.tsx

<img width="190" alt="image" src="https://user-images.githubusercontent.com/62999161/224813339-206d5022-534b-4e3c-b653-ad3903f6db37.png">


expose the options in the action button:

* createNewPsi - creates a new psi instance

* cloneCurrentPsi - clone the current psi

* deleteCurrentPsi - deletes the current psi

* toggleAdminViewMode - enter/exit admin view

* toggleCompactView - enter/exit the compact psi view

* importNewPsi - allow user to import a file of psi type

* exportCurrentPsi - export the current psi into a file


### psi matrix

#### data block

##### data-block-view-mode.tsx

<img width="513" alt="image" src="https://user-images.githubusercontent.com/62999161/224813891-8a6cb1e6-88af-48c3-a541-ab17900a2433.png">

* copyDataBlockIntoClipboard - copies the current block ref into the instance store

* goToEditMode - Switch the block from view mode to edit mode

* deleteDataBlock - Deletes this data block

* Also contains the Admin View meta data display mode


#### psi-matrix-cell.tsx

<img width="539" alt="image" src="https://user-images.githubusercontent.com/62999161/224814689-9a3ec91a-d7e6-48e1-b726-14e3b033dd2f.png">

* onEditModeExit - Exit the edit mode and make the block into view mode

* createNewEditMode - On adding new block or editing existing one go into edit mode

* pasteFromClipboard - paste the data copied from a block

* renderEditor - Renders the editor when we are in edit mode

* renderActions - Renders the cell actions such as paste and add new block

* renderViewModeBlocks - iterate over the view mode blocks and renders them


#### psi-matrix-container.tsx

<img width="1770" alt="image" src="https://user-images.githubusercontent.com/62999161/224815716-c11ac259-f89c-4854-b8b6-06c8b2b257d2.png">


Renders the whole table of psi

* onItemDropped - handles drop of dragged item from the psi


#### psi-scroller.tsx

<img width="1769" alt="image" src="https://user-images.githubusercontent.com/62999161/224816058-dbf4f3a8-5b92-445c-9300-5629ef843c59.png">

* onLeftArrowClicked - Scroll to preview psi

* onRightArrowClicked - Scroll to next psi

* AddNewRow - Allows you to add a new psi

### footer

#### footer.tsx
Renders the website footer

<img width="1782" alt="image" src="https://user-images.githubusercontent.com/62999161/224817351-94f5760a-fe44-4363-ac17-f1ae90a77761.png">
 

### header

#### header.tsx
Renders the website header

* onImportClicked - lets the user select a file to import project from

* onExportClicked - exports the current project for the user


<img width="1788" alt="image" src="https://user-images.githubusercontent.com/62999161/224817804-0933a47e-e02d-400b-a719-1f308630075a.png">

 
