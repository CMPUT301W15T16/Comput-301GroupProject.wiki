Edit by Tiancheng Shen

##### Add a Claim
|||
|----:|-----|
|Use Case Name|Add Claim|	
|User Stories|US01.01.01; US01.02.01|
|Participating Actors|Claimant|
|Goal|Add a claim includes name, start date, end date, destination, reason, etc.|
|Trigger|New Claim button|	
|Precondition| Claimant logged on|	
|Postcondition| Claim saved and can be saw on claim list|
|Basic Flow|
1|Claimant presses New Claim button|
2|Enter the edit page|
3|Claimant inputs information of a claim|
4|Claimant presses Save button|
##### View a Claim with Details
|||
|----:|-----|
|Use Case Name|View Claim|	
|User Stories|US01.03.01|
|Participating Actors|Claimant|
|Goal|View an expense claim with details|
|Trigger|Long click on the claim|	
|Precondition|At least one created claim|	
|Postcondition|Device shows details of the claim on screen|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Back button|
##### Edit a Claim
|||
|----:|-----|
|Use Case Name|Edit Claim|	
|User Stories|US01.04.01|
|Participating Actors|Claimant|
|Goal|Edit a created claim|
|Trigger|Long click on the claim, then click Edit button|	
|Precondition|At least one created claim, which is not submitted or approved|	
|Postcondition|The content of the claim has been updated|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button|
4|Enter the edit page and update|
5|Claimant clicks Save button|
|Exceptions|The claim has been submitted or approved|
##### Delete a Claim
|||
|----:|-----|
|Use Case Name|Delete Claim|	
|User Stories|US01.05.01|
|Participating Actors|Claimant|
|Goal|Delete the claim|
|Trigger|Enter the edit page, then click Delete button|	
|Precondition|At least one created claim, which is not submitted or approved|	
|Postcondition|The claim has been deleted from the claim list|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks Delete button|
|Exceptions|The claim has been submitted or approved|
##### Data Persistence
|||
|----:|-----|
|Use Case Name|Save Claim|	
|User Stories|US01.06.01|
|Participating Actors|Claimant|
|Goal|Data is persistent in the app|
|Trigger|Claimant restart the app|	
|Precondition|At least one created claim|	
|Postcondition|Data is persistent after restart the app|
|Basic Flow|
1|Claimant creates at least one claim|
2|Claimant quits the app|
3|Claimant clicks the app|
4|Device shows home page|
##### View the Claim List
|||
|----:|-----|
|Use Case Name|List Claim|	
|User Stories|US02.01.01; US02.02.01|
|Participating Actors|Claimant|
|Goal|See a list of claims with details sorted by starting date|
|Trigger|After log on and there is at least one claim|	
|Precondition|At least one created claim|	
|Postcondition|See a list of claims with details sorted by starting date|
|Basic Flow|
1|Claimant logs on|
2|Claimant has at least one claim|
3|Device shows claim list|
##### Add A Tag for A Claim
|||
|----:|-----|
|Use Case Name|Add Tag|	
|User Stories|US03.01.01|
|Participating Actors|Claimant|
|Goal|Add tag(s) to a created claim|
|Trigger|Enter the edit page, then click Manage Tag button, then click Add Tag button|	
|Precondition|At least one created claim|	
|Postcondition|The claim has tag(s) and it can be seen on claim list and claim details|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks Manage Tag button|
5|Claimant clicks Add Tag button|
6|Claimant inputs an alphanumeric tag|
7|Claimant clicks Save button|
##### Manage Tags for A Claim
|||
|----:|-----|
|Use Case Name|Manage Tag|	
|User Stories|US03.02.01|
|Participating Actors|Claimant|
|Goal|List, add, rename, and delete a tag|
|Trigger|Enter the edit page, then click Manage Tag button|	
|Precondition|At least one created claim|	
|Postcondition|Tags can be listed, added, renames, deleted|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks Manage Tag button|
5|Claimant chooses the function he wants|
6|Claimant clicks Save button|
##### Filter the List of Claims by Tags
|||
|----:|-----|
|Use Case Name|Filter by Tag|	
|User Stories|US03.03.01|
|Participating Actors|Claimant|
|Goal|List all claims with the tags match requirement|
|Trigger|The Search by Tags button at claim list page|	
|Precondition|At least one created claim with a tag|	
|Postcondition|All claims with the tags match requirement have been listed on the claim list|
|Basic Flow|
1|Claimant inputs required tag in text field|
2|Claimant clicks on Search by Tags button|
##### Add an Expense Item to a Claim
|||
|----:|-----|
|Use Case Name|Add Item|	
|User Stories|US04.01.01; US04.02.01; US04.03.01; US04.04.01; US04.08.01|
|Participating Actors|Claimant|
|Goal|Add an expense item to a claim|
|Trigger|Enter the claim edit page, then click View/Add Expense button, then click Add Expense button|	
|Precondition|At least one created claim|	
|Postcondition|Expense items and details have been added to the claim|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant clicks Add Expense button|
6|Claimant inputs information of an item|
7|Claimant clicks Update button|
|Exception|The claim has been submitted or approved|
##### View an Expense Item with Details
|||
|----:|-----|
|Use Case Name|View Item|	
|User Stories|US04.05.01|
|Participating Actors|Claimant|
|Goal|View an expense item with details|
|Trigger|Long click on an expense item|	
|Precondition|At least one created claim|	
|Postcondition|Device shows details of the item on screen|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on an item|
6|Device shows details of the item on screen|
7|Claimant clicks Back Button|
##### Edit an Expense Item of a Claim
|||
|----:|-----|
|Use Case Name|Edit Item|	
|User Stories|US04.06.01|
|Participating Actors|Claimant|
|Goal|Edit a created expense item|
|Trigger|Long click on an expense item, then click Edit button|	
|Precondition|At least one created item|	
|Postcondition|The content of the item has been updated|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on an item|
6|Device shows details of the item on screen|
7|Claimant clicks Edit button|
8|Enter the item edit page and update|
9|Claimant clicks Update button|
|Exception|The claim has been submitted or approved|
##### Delete an Expense Item from an Item List
|||
|----:|-----|
|Use Case Name|Delete Item|	
|User Stories|US04.07.01|
|Participating Actors|Claimant|
|Goal|Delete an expense item from item list|
|Trigger|Long click on an expense item, then click Edit button, then click Delete button|	
|Precondition|At least one created item|	
|Postcondition|The item has been deleted from the item list|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on an item|
6|Device shows details of the item on screen|
7|Claimant clicks Edit button|
8|Claimant clicks Delete button|
|Exception|The claim has been submitted or approved|
##### View the Expense Item List with Details
|||
|----:|-----|
|Use Case Name|List Item|	
|User Stories|US05.01.01|
|Participating Actors|Claimant|
|Goal|See a list of items with details sorted by entry|
|Trigger|Enter the claim edit page, then click View/Add Expense button|	
|Precondition|At least one created item|	
|Postcondition|See a list of items with details sorted by entry|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
##### Attach a Photo of Receipt to an Expense Item
|||
|----:|-----|
|Use Case Name|Attach Photo|	
|User Stories|US06.01.01; US06.04.01|
|Participating Actors|Claimant, Sysadmin|
|Goal|Attach a photo of receipt to an expense item|
|Trigger|Enter the item edit page, then click Attach Photo button|	
|Precondition|At least one created item|	
|Postcondition|A photo has been attached to an item|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on a created item|
6|Claimant clicks Edit button and enter the item edit page|
7|Claimant clicks Attach Photo button|
8|Claimant chooses a photo and upload to the app|
9|Sysadmin check if the image is under 65536 bytes|
10|Claimant clicks Update button|
|Exception|
1|The claim has been submitted or approved|
2|The image is above 65536 bytes in size|
##### View the Photo of the Receipt of the Item
|||
|----:|-----|
|Use Case Name|View Photo|	
|User Stories|US06.02.01|
|Participating Actors|Claimant|
|Goal|View the photo of receipt of an item|
|Trigger|Long click on an expense item|	
|Precondition|At least one created item with a photo|	
|Postcondition|Device shows a photo and other details of an item|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on an item|
6|Device shows details of the item on screen|
7|Claimant clicks Back Button|
##### Delete the Photo from the Expense Item
|||
|----:|-----|
|Use Case Name|Delete Photo|	
|User Stories|US06.03.01|
|Participating Actors|Claimant|
|Goal|Delete a photo from a created item|
|Trigger|Enter item edit page, then click Delete Photo button|	
|Precondition|At least one created item with a photo|	
|Postcondition|The photo has been deleted from the item|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on a created item|
6|Claimant clicks Edit button and enter the item edit page|
7|Claimant clicks Delete Photo button|
|Exception|The claim has been submitted or approved|