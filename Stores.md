## psi-cell-store.ts

Handles the state of a cell

* popFreeTextStateById - removes a data block from a cell

* initData - initializes the store from a data

* createNewEmptyDataBlock - creates a new empty data block

* addDataBlock - add an existing data block to this cell

* pasteFromClipboard - paste a data block from a clipboard to this cell

* updateCurrentlyEditedState - updates the currently edited block to another block by id

* deleteStateById - deletes a data block by an id

* exitEditMode - exit the edit mode for an edited data block

* updateFromJson - updates the store data from a json


## psi-data-block-store.ts

* initData - initializes the store from a data

* updateFromJson - updates the store data from a json

* copyCurrentBlockIntoClipboard - copy this block into the clipboard

* setCellStore - update the block to his new cell

* deleteDataBlock - deletes the data block

* goToEditMode - set the block to edit mode

* setState - update the block and save it's meta data of the editing


## psi-instance-store.ts

* setCurrentPsiIndex - update the currently viewed psi

* createNewPsi - adds a new psi

* cloneCurrentPsi - copies current psi into new psi

* addNewPsi - adds a blank new psi

* setStateClipboard - sets that a clipboard item has been copied

* toggleAdminViewMode - toggle if we're in admin mode or not

* toggleCompactView - toggle if we're in compact mode or not

* deleteCurrentPsi - deletes current psi

* setAppName - choose a new name for the project

* setCurrentEditor - sets the current editor

* updateFromJson - updates the store data from a json

* initData - initializes the store from a data

* loadData - load imported data


## psi-row-store.ts

* updateFromJson - updates the store data from a json

* initData - initializes the store from a data

* setPhaseString - updates the phase name


## single-psi-store.ts

* updateFromJson - updates the store data from a json

* initData - initializes the store from a data

* setColumnText - updates the column name

* deleteRow - deletes a row if allowed

* AddNewRow - adds a new row

* setPsiName - sets current psi name

