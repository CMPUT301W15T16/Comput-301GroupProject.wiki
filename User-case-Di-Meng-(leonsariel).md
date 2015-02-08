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
* addFlag
* deleteFlag
* editFlag
* **Functions for communication between approver and user**
* userSubmit
* approverSubmit
* approverReturn
* approverComment
* approverViewClaim
* userReceiveViewClaim
UserAddExpense
* UserAddTag
* UserDeleteExpense
* UserDeleteClaim
* UserEditClaim
* UserEditExpense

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
##### Use Case 4: deleteTag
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
##### Use Case 4: UserAddExpense
|||
|----:|-----|
|Name | UserAddExpense|
|Actor | User|
Goal | Add a expense item to a claim | 
Trigger | User selects add expense| 
Precondition | User has a expense to add, claim exists and claim is in editable status| 
Postcondition | Expense is added to claim|
Basic Flow 1| System displays add/edit expense view|
2| User enters expense information|
3| User chooses to exit add/edit expense view|
4| System displays updated expense list|
Exception 2| Expense name already exists |
2.1| System prompts user to change name|
2.2| Expense name is left blank|
2.3|System prompts user to input expense name|
##### Use Case 5: UserDeleteExpense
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
##### Use Case 6: UserEditExpense
|||
|----:|-----|
|Name | UserEditExpense|
|Actor | User|
Goal | Edit a expense from current claim | 
Trigger | User selects edit expense| 
Precondition | User knows what they want to change, and claim is editable| 
Postcondition | User changes are made to the expense|
Basic Flow 1| System displays edit/add expense view|
2| User chooses to either make a change or not to make a change|
3| User exits edit/add expense view|
Exception 2| User changes name to be blank or duplicate of another expense|
2.1|Systems undo's changes and prompts user to enter new claim name|
 