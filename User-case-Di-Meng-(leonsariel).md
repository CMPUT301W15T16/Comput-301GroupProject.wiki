* **Functions for Claims**
* addClaim
* deleteClaim
* editClaim
* addClaimTag
* deleteClaimTag
* editClaimTag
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
##### Use Case 2: UserDeleteClaim
|||
|----:|-----|
|Name | UserDeleteClaim|
|Actor | User|
Goal | Delete a claim from current claim list | 
Trigger | User select delete claim| 
Precondition | Claim exists| 
Postcondition | Claim is deleted from list|
Basic Flow 1| Claim is selected to be deleted by user|
2| System displays new list after deletion|
Exception 1||
##### Use Case 3: UserEditClaim
|||
|----:|-----|
|Name | UserEditClaim|
|Actor | User|
Goal | Edit a claim from current claim list | 
Trigger | User selects edit claim| 
Precondition | User knows what they want to change, and claim is editable| 
Postcondition | User changes are made to the claim|
Basic Flow 1| System displays edit/add claim view|
2| User chooses to either make a change or not to make a change|
3| User exits edit/add claim view|
Exception 2| User changes name to be blank or duplicate of another claim|
2.1|Systems undo's changes and prompts user to enter new claim name|
2.2|User changes claim end-date to be before claim start date|
2.3|System undo's changes and prompts user to enter new end-date or start date|
2.4|User changes claim start-date to be after claim end date|
2.5|System undo's changes and prompts user to enter new end-date or start date|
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
 
##### Use Case 7: UserAddTag
|||
|----:|-----|
|Name | UserAddTag|
|Actor | User|
Goal | Add a tag to a claim | 
Trigger | User select add tag function| 
Precondition | User wants to add a tag| 
Postcondition | Tag is added to claim|
Basic Flow 1| System displays add tag view |
2| User selects tag from list of current or enters new tag name|
3| User selects add tag|
4| System displays claim with tag|
Exception | |