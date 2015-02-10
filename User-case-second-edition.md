##### Expense Claims / Overall
|||
|----:|-----|
|ID|Description|
|US01.01.01|As a claimant, I want make an expense claim that records my name, a starting date of travel, and an ending date of travel.|
|US01.02.01|	As a claimant, I want an expense claim to record one or more destinations of travel and an |associated reason for travel to each destination.|
|US01.03.01|	As a claimant, I want to view an expense claim and its details.|
|US01.04.01|	As a claimant, I want to edit an expense claim while changes are allowed.|
|US01.05.01|	As a claimant, I want to delete an expense claim while changes are allowed.
|US01.06.01|	As a claimant, I want entered information to be remembered, so that I do not lose data.|

##### Expense Claims / Listing
|||
|----:|-----|
|ID|	Description|
|US02.01.01|	As a claimant, I want to list all my expense claims, showing for each claim: the starting date of |travel, the destination(s) of travel, the claim status, tags, and total currency amounts.|
|US02.02.01|	As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible.|
##### Expense Claims / Tags
|||
|----:|-----|
|ID|	Description|
|US03.01.01|	As a claimant, I want to give an expense claim one or more alphanumeric tags, so that claims can be organized by me into groups.|
|US03.02.01|	As a claimant, I want to manage my personal use of tags by listing the available tags, adding a tag, renaming a tag, and deleting a tag.|
|US03.03.01|	As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags.|
##### Expense Items / Overall
|||
|----:|-----|
|ID|	Description|
|US04.01.01|	As a claimant, I want to make one or more expense items for an expense claim, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.|
|US04.02.01|	As a claimant, I want the category for an expense item to be one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.|
|US04.03.01|	As a claimant, I want the currency for an expense amount to be one of CAD, USD, EUR, GBP, CHF, JPY, or CNY.|
US04.04.01|	As a claimant, I want to manually flag an expense item with an incompleteness indicator, even if all item fields have values, so that I am reminded that the item needs further editing.|
US04.05.01|As a claimant, I want to view an expense item and its details.|
US04.06.01|	As a claimant, I want to edit an expense item while changes are allowed.|
US04.07.01|	As a claimant, I want to delete an expense item while changes are allowed.|
US04.08.01|	As a claimant, I want the entry of an expense item to have minimal required navigation in the user interface.|
##### Expense Items / Listing
|||
|----:|-----|
|ID	|Description|
|US05.01.01	|As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.|
##### Expense Items / Receipts
|||
|----:|-----|
|ID|	Description|
|US06.01.01|	As a claimant, I want to optionally take a single photograph of a receipt and attach the photograph to an editable expense item, so that there is supporting documentation for the expense item in case the physical receipt is lost.|
|US06.02.01|	As a claimant, I want to view any attached photographic receipt for an expense item.|
|US06.03.01|	As a claimant, I want to delete any attached photographic receipt on an editable expense item, so that unclear images can be re-taken.|
|US06.04.01|	As a sysadmin, I want each receipt image file to be under 65536 bytes in size.|
##### Expense Claims / Statuses
|||
|----:|-----|
|ID	|Description|
|US07.01.01|	As a claimant, I want to submit an expense claim for approval, denoting the claim status as submitted, with no further changes allowed by me to the claim information (except the tags).|
|US07.02.01|	As a claimant, I want a visual warning when trying to submit an expense claim when there are fields with missing values or there are any incompleteness indicators on the expense items.|
|US07.03.01|	As a claimant, I want a submitted expense claim that was not approved to be denoted by a claim status of returned, with further changes allowed by me to the claim information.|
|US07.04.01|	As a claimant, I want a submitted expense claim that was approved to be denoted by a claim status of approved, with no further changes allowed by me to the claim information (except the tags).|
|US07.05.01|	As a claimant, I want to see the name of the approver and any comment(s) from the approver on a returned or approved claim.|
##### Expense Claims / Approval
|||
|----:|-----|
|ID|	Description|
|US08.01.01|As an approver, I want to view a list of all the expense claims that were submitted for approval, which have their claim status as submitted, showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.|
|US08.02.01|	As an approver, I want the list of submitted expense claims to be sorted by starting date of travel, in order from oldest to most recent, so that older claims are considered first.
|US08.03.01|	As an approver, I want to view all the details of a submitted expense claim.|
|US08.04.01|	As an approver, I want to list all the expense items for a submitted claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt.|
|US08.05.01|	As an approver, I want to view any attached photographic receipt for an expense item.|
|US08.06.01|	As an approver, I want to add a comment to a submitted expense claim, so that I can explain why the claim was returned or provide accounting details for a payment.|
|US08.07.01|	As an approver, I want to return a submitted expense claim that was not approved, denoting the claim status as returned and setting my name as the approver for the expense claim.|
|US08.08.01|	As an approver, I want to approve a submitted expense claim that was approved, denoting the claim status as approved and setting my name as the approver for the expense claim.|
##### Expense Claims / Offline
|||
|----:|-----|
|ID|	Description|
|US09.01.01|	As a claimant, I want to make and work on expense claims and items while offline, and push application and expense information online once I get connectivity.|
* the following users cases are written as the first edition*
* **Functions for Claims**
* addClaim
* deleteClaim
* editClaim
* addEditClaimTag
* deleteClaimTag
* filterClaimTag
* **Functions for expenses**
* addExpense
* deleteExpense
* editExpense
* addEditFlag
* deleteFlag

* **Functions for communication between approver and user**
* userSubmit
* approverSubmit
* approverReturn
* approverComment
* approverViewClaim
* userReceiveViewClaim

##### Use Case 1: UserAddClaim
|||
|----:|-----|
|Name | addClaim|
|Actor | User|
Goal | add a claim | 
Trigger | User hit add claim button| 
Precondition | User has a claim | 
Postcondition | Claim is added to Claimlist with its imformation(date,name,ex..)|
Basic Flow 1| System displays add claim view|
2| User enters all the information|
3|User finished and hit addtoList button and return to the claimlist|
Exception 1|reduplicative claims(have the same name)|
1| Warning user to change a name|
##### Use Case 2: deleteClaim
|||
|----:|-----|
|Name | deleteClaim|
|Actor | User|
Goal | Delete a claim fromclaim list | 
Trigger | User long click the claim in claimList| 
Precondition | Claim exists| 
Postcondition | Claim is deleted from list|
Basic Flow 1| Claim in ClaimList is been long-clicked |
2| System pop out a dialog to ask if user wants to delete a claim|
3| user click delete
4| back to the claimList and delete the claimList
Exception 1||
1| user clicked cancel in the dialog and system do nothing
##### Use Case 3: UserEditClaim
|||
|----:|-----|
|Name | editClaim|
|Actor | User|
Goal | Edit a claim from claimList | 
Trigger | User clicked claim in claimList| 
Precondition | claims existed and not been approved| 
Postcondition | the changed claim return to the claimList|
Basic Flow 1| System turns into add/edit claimview|
2| User make their changes|
3| User saves and exits edit/add claimview|
Exception 2| User changes name is empty or duplicated|
2.1|Systems give warning to user and do nothing with the changes|
##### Use Case 4: addEditTag
|||
|----:|-----|
|Name | addEditTag|
|Actor | User|
Goal | Add a tag to a claim or edit an existed tag | 
Trigger | User select and click the claim in the claimList and check the checkbox for the make new tag in addClaim Veiw| 
Precondition | User wants to add or edit a tag| 
Postcondition | Tag is saved to claim|
Basic Flow 1| System displays add tag view |
2| User enters tag name|
3| User hit add tag|
4| System displays claim with tag|
Exception | |
1|user enter empty tag name and
1.1| system give warning of empty tag and asked if wants to re-enter a tag or cancel the action.
1.2| if cancel return to claimList view.
1.3| if re-enter return to textfield of tag's name.
##### Use Case 5: deleteTag
|||
|----:|-----|
|Name | deleteTag|
|Actor | User|
Goal | delete a tag for exist claim | 
Trigger | User uncheck the checkbox for tags in addClaim View| 
Precondition | claim have a existed tag| 
Postcondition | tags been deleted|
Basic Flow 1| uncheck the check box for tags
2| hit add/edit button and return to claimList

##### Use Case 6: filterTag
|||
|----:|-----|
|Name | filterTag|
|Actor | User|
Goal | filter out the claims with specific tags | 
Trigger | user click filter in the menu and filter out the claims that have requiring tags| 
Precondition |the claim list is not empty and at least one of it have a tag| 
Postcondition | filter out the claims with right tags|
Basic Flow 1| System displays filter tagsview |
2| User enters filter requiment|
3| User hit filter|
4| System displays claim with required tag|
Exception | |
1|user enter empty tag requirements 
1.1| system give warning of empty requirement and asked if wants to re-enter a requirement or cancel the action.
1.2| if cancel return to claimList view.
1.3| if re-enter return to textfield of tag's name.


##### Use Case 7:addExpense
|||
|----:|-----|
|Name | addExpense|
|Actor | User|
Goal | Add an expense item to a claim | 
Trigger | User hit add expense| 
Precondition | claim is editable(not on submit status)| 
Postcondition | Expense is added to claim|
Basic Flow 1| System displays add/edit expenseView|
2| User enters expense information|
3| User chooses to exit add/edit expense view|
4| System back to expense list and display it|
Exception 2| Expense duplicated|
2.1| System warning user to change a name or exit|
2.2| Expense name is empty|
2.3|System warning user to add a name or exit|
##### Use Case 8: UserDeleteExpense
|||
|----:|-----|
|Name | UserDeleteExpense|
|Actor | User|
Goal | Delete a expense item from a claim | 
Trigger | User selects delete expense| 
Precondition | User has a expense to add, claim exists and claim is in editable status| 
Postcondition | Expense is deleted from claim|
Basic Flow 1| User selects the expense to be deleted|
2| System deletes expense and displays new expense list|
Exception | |
##### Use Case 9: editExpense
|||
|----:|-----|
|Name | editExpense|
|Actor | User|
Goal | Edit a expense from selected claim | 
Trigger | User selects edit expense| 
Precondition | and claim is editable| 
Postcondition | save the changed expenses and return to the expenseList|
Basic Flow 1| System displays edit/add expense view|
2| User start editing the expenses|
3| User exits edit/add expense view|
Exception 2| User changes name to be empty or duplicate of another expense|
2.1|Systems give warning to the user and ask if they wants to re-enter the name or just exit|
 
##### Use Case 10: addEditFlag
|||
|----:|-----|
|Name | UserAddTag|
|Actor | User|
Goal | Add and edit a tag to a claim | 
Trigger | User check the checkbox for flags in addExpense view| 
Precondition | User have a flag that wants to add| 
Postcondition | flag is added to expense and return to the expenseList|
Basic Flow 1| System displays add claimView |
2| User check the checkbox for flags and give a name to it
3| User hit add/edit and return to the claimList|
Exception | |
##### Use Case 5: deleteFlag
|||
|----:|-----|
|Name | deleteFlag|
|Actor | User|
Goal | delete a tag for exist expense| 
Trigger | User uncheck the checkbox for tags in addExpense View| 
Precondition | claim have a existed flag| 
Postcondition | flags been deleted|
Basic Flow 1| uncheck the check box for flags
2| hit add/edit button and return to claimList
##### Use Case: userSubmit
|||
|----:|-----|
|Name | userSubmit|
|Actor | User|
Goal |submit the claim |
Trigger | User click on the submit button| 
Precondition | User finished editing claims and expenses and ready to be submitted|
Postcondition | claim submitted|
Basic Flow 1| User click on the particular claim that they want to submit
2| hit submit button and system prompts submission of the claim
##### Use Case: approverSubmit
|||
|----:|-----|
|Name | approverSubmit|
|Actor | approver|
Goal |Approver approved claim submission from users|
Trigger | User clicked on the submit button and waiting for approval| 
Precondition | User submitted his claim that sent to the approver|
Postcondition | successfully submitted and status change to approved|
Basic Flow 1| system prompts submitted claim and send it to approver
2| approver approved the claim and change user's claim status to approved
##### Use Case: approverReturn
|||
|----:|-----|
|Name | approverReturn|
|Actor | approver|
Goal |Approver disapprove user's claim submission, status change into returned|
Trigger | User clicked on the submit button and waiting for approval| 
Precondition | User submitted his claim that sent to the approver|
Postcondition |submitted disapproved, claim is returned and status change to returned|
Basic Flow 1| system prompts submitted claim and send it to approver
2| approver disapprove the claim, claim is returned to the user
##### Use Case: approverComment
|||
|----:|-----|
|Name | approverComment|
|Actor | Approver|
Goal |Approver comments on user's claim submission|
Trigger | User clicked on the submit button and waiting for approval| 
Precondition | User submitted his claim that sent to the approver|
Postcondition |user's claim is sent and waiting for approver's comment|
Basic Flow 1| system prompts submitted claim and send it to approver
2| approver comments on the claim
##### Use Case: approverViewClaim
|||
|----:|-----|
|Name | approverViewClaim|
|Actor | Approver|
Goal |Approver viewed on user's claim submission|
Trigger | User clicked on the submit button and waiting for approval| 
Precondition | User submitted his claim that sent to the approver|
Postcondition |approver has viewed user's claim submission|
Basic Flow 1| system prompts submitted claim and send it to approver
2| approver viewed on the claim
##### Use Case: userRecieveViewClaim
|||
|----:|-----|
|Name | userReceiveViewClaim|
|Actor | User|
Goal |user recieved viewclaim after Approver viewed on user's claim submission|
Trigger | User clicked on the submit button and waiting for approval| 
Precondition | user submitted his claim, approver reading the viewClaim from user|
Postcondition |user received viewclaim after approver has viewed and sent the viewedClaim|
Basic Flow 1| system prompts submitted claim and send it to approver
2| approver viewed on the claim and sent it back to the user
3|user received the viewClaim from approver