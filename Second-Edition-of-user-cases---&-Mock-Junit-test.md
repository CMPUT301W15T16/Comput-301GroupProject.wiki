Use Cases are edited by Tiancheng Shen & Di Meng.
Test Cases are edited by Tiancheng Shen, Chris Lin,Qi Tan& Yeni Adeyemo (omoyeni).

##### Expense Claims / Overall
|||
|----:|-----|
|ID|Description|
|US01.01.01|As a claimant, I want make an expense claim that records my name, a starting date of travel, and an ending date of travel.|
|US01.02.01|	As a claimant, I want an expense claim to record one or more destinations of travel and an　associated reason for travel to each destination.|
|US01.03.01|	As a claimant, I want to view an expense claim and its details.|
|US01.04.01|	As a claimant, I want to edit an expense claim while changes are allowed.|
|US01.05.01|	As a claimant, I want to delete an expense claim while changes are allowed.
|US01.06.01|	As a claimant, I want entered information to be remembered, so that I do not lose data.|

<!-- Use Case 01.01.01 -->
<a name="01.01.01"></a> 
### UC 01.01.01 Test Cases:
    public void testClaim() {
        String claimName = "test";
        Date startDate = new Date(111)
        Date endDate = new Date(222)
        Claim claim = new Claim(claimName, startDate, endDate);
        assertTrue("claimName is not equal", claimName.equals(claim.getName()));
        assertTrue("Start date is not equal", startDate.equals(claim.getstartDate()));
    　　assertTrue("End date is not equal", endDate.equals(claim.getendDate()));
    }
　　　　　
<!-- Use Case 01.02.01 -->
<a name="01.02.01"></a> 
### UC 01.02.01 Test Cases:
    public void AddDestinationTest() {
        String des = "Destination";
        String des2 ="Destination2";
        String reason1 = "reason1";
        String reason2 = "reason2";
        Destination destination = new Destination(des,reason1);
        Destination destination2 = new Destination(des2,reason2);
        assertTrue("Destination1 is not equal", destination.getDestination.equals(des));
        assertTrue("Reason1 is not equal", destination.getReason.equals(reason1));
        assertTrue("Destination2 is not equal", destination.getDestination.equals(des2));
        assertTrue("Reason2 is not equal", destination.getReason.equals(reason2));
    　　assertFalse("Two Destinations are equal", destination.equals(destination2));
    }


<!-- Use Case 01.03.01 -->
<a name="01.03.01"></a> 
### UC 01.03.01 Test Cases:
    public void viewClaimTest() {
        ClaimActivity activity = claimActivity();
        TextView claimName = (TextView) activity.findViewById(R.id.ClaimName);
        TextView startDate = (TextView) activity.findViewById(R.id.StartDate);
        TextView endDate = (TextView) activity.findViewById(R.id.EndDate);
        assertNotNull("activity",activity);
        assertNotNull("ClaimName",claimName);
        assertNotNull("StartDate",startDate);
        assertNotNull("EndDate",endDate);
    }
　　　　　
<!-- Use Case 01.04.01 -->
<a name="01.04.01"></a> 
### UC 01.04.01 Test Cases:
    public void editClaimTest() {
        String claimName = "test";
        Date startDate = new Date(111);
        Date endDate = new Date(222);
        String editName ="different";
        Date diffStart = new Date(333);
        Date diffEnd = new Date(444);
        Claim claim = new Claim(claimName, startDate, endDate);
        claim.setName(editName);
        claim.setStartDate(diffStart);
        claim.setEndDate(diffEnd);
        assertTrue("Name did not change", claimName.equals(claim.getName()));
        assertTrue("startDate did not change", startDate.equals(claim.getStartDate()));
        assertTrue("endDate did not change", endDate.equals(claim.getEndDate()));
    }


<!-- Use Case 01.05.01 -->
<a name="01.05.01"></a> 
### UC 01.05.01 Test Cases:
    public void deleteClaimTest() {
        String claimName = "test";
        Date startDate = new Date(111)
        Date endDate = new Date(222)
        Claim claim = new Claim(claimName, startDate, endDate);
        ClaimList claimList = new ClaimList();
        claimList.addClaim(claim);
        assertTrue("claim list size isn's big enough",claimList.size() == 1);
        assertTrue("",claimList.contains(claim));
        claimList.deleteClaim(claim);
        assertTrue("claim list size isn't small enough",claimList.size() == 0);
        assertFalse("Test Claim still contained?",claimList.contains(claim));
        
    }

<!-- Use Case 01.06.01 -->
<a name="01.06.01"></a> 
### UC 01.06.01 Test Cases:
    public void SaveClaimTest(){
        Activity activity = getActivity();
        Claim claim = new Claim();
        claim.setName(“A”);
        claim.setStartDate(new Date(123));
        claim.setEndDate(new Date(321));
        claim.setDestination(“B”);
        claim.setReason(“C”);
        activity.onDestory();
        activity.onCreate();
        assertEquals(“name”, claim.getName(), ”A”);
        assertEquals(“start date”, claim.getStartDate(), new Date(123));
        assertEquals(“end date”, claim.getEndDate(), new Date(321));
        assertEquals(“destination”, claim.getDestination(), “B”);
        assertEquals(“reason”, claim.getReason(), “C”);
    }

##### Expense Claims / Listing
|||
|----:|-----|
|ID|	Description|
|US02.01.01|	As a claimant, I want to list all my expense claims, showing for each claim: the starting date of |travel, the destination(s) of travel, the claim status, tags, and total currency amounts.|
|US02.02.01|	As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible.|

<!-- Use Case 02.01.01 -->
<a name="02.01.01"></a> 
### UC 02.01.01 Test Cases:
    public void ListClaimTest(){
        ClaimList claimlist = new ClaimList();
        int claimcount = claimlist.getClaimCount();
        Claim claim = new Claim();
        claimlist.addClaim(claim);
        assertTrue(“List works”, claim.equals(claimlist.getclaim(claimcount));
    }

<!-- Use Case 02.02.01 -->
<a name="02.02.01"></a> 
### UC 02.02.01 Test Cases:
    public void ListSortTest(){
        ClaimList claimlist = new ClaimList();
        int claimcount = claimlist.getClaimCount();
        if claimcount > 1 {
            Date date1 = claimlist.getclaim(0).getStartDate();
            Date date2 = claimlist.getclaim(1).getStartDate();
            for (int i = 1, i < claimcount, i++) {
                assertTrue(“Claim sorts right”, date1.before(date2));
                date1 = date2;
                date2 = claimlist.getclaim(i).getStartDate();
            }
        }
    }

##### Expense Claims / Tags
|||
|----:|-----|
|ID|	Description|
|US03.01.01|	As a claimant, I want to give an expense claim one or more alphanumeric tags, so that claims can be organized by me into groups.|
|US03.02.01|	As a claimant, I want to manage my personal use of tags by listing the available tags, adding a tag, renaming a tag, and deleting a tag.|
|US03.03.01|	As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags.|

<!-- Use Case 03.01.01 -->
<a name="03.01.01"></a> 
### UC 03.01.01 Test Cases:
    public void AddTagTest() {
        Claim claim = new Claim();
        claim.addTag(“A”);
        assertTrue(“Tag added”, claim.findTag(“A”))
    }

<!-- Use Case 03.02.01 -->
<a name="03.02.01"></a> 
### UC 03.02.01 Test Cases:
    public void ManageTagTest() {
        Claim claim = new Claim();

        claim.addTag(“A”);
        claim.renameTag(“A”,”B”);
        assertTrue(“Tag renamed”, claim.findTag(“B”));

        claim.addTag(“C”);
        claim.deleteTag(“C”);
        assertFalse(“Tag deleted”, claim.findTag(“C”));

        TagList taglist = new TagList();
        int tagcount = taglist.getTagCount();
        if tagcount > 1 {
            String string1 = taglist.gettag(0).getInitial();
            String string2 = taglist.gettag(1).getInitial();
            for (int i = 1, i < tagcount, i++) {
                assertTrue(“Tag sorts right”, string1.before(string2));
                string1 = string2;
                string2 = taglist.gettag(i).getInitial();
	    }
        }
    }

<!-- Use Case 03.03.01 -->
<a name="03.03.01"></a> 
### UC 03.03.01 Test Cases:
    public void FilterByTagTest(){
        Claim claim = new Claim();
        claim.addTag(“A”,”B”);

    }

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
###UC 04.01.01 Test Cases:
      



    public void testExpenseItems040101(){
		//Data initial
	    Expense expense = Case.newExpense();
	    Expense expense2 =Case.newExpense();
	    Date date1= new Date(111);
	    Date date2= new Date(222);
	    String category1 = "aaa";
	    String category2 = "bbb";
	    String text1 = "ccc";
	    String text2 = "ddd";
	    int amount1 = 1;
	    int amount2 = 2;
	    String unit1 ="CAD";
	    String unit2= "USD";
	    
	    
	    
	    
	    //Add 2 different expense in one Claim Case 
	    Case.addExpenseDate(expense,date1);
	    Case.addExpenseDate(expense2,date2);
	    Case.addExpenseCategory(expense,category1);
	    Case.addExpenseCategory(expense2,category2);
	    Case.addExpenseDescription(expense,text1);
	    Case.addExpenseDescription(expense2,text2);
	    Case.addExpenseAmountSpent(expense,amount1);
	    Case.addExpenseAmountSpent(expense2,amount2);
	    Case.addExpenseUnit(expense,unit1);
	    Case.addExpenseUnit(expense2,unit2);
	    
	    
	    
	    
	    //test if it is work
	    assertTrue("Date1 is not wrote in", date1.equals(Case.getExpenseDate(expense)));
	    assertTrue("Date2 is not wrote in", date2.equals(Case.getExpenseDate(expense2)));
	    assertTrue("Category1 is not worte in", category1.equals(Case.getExpenseCategory(expense)));
	    assertTrue("Category2 is not worte in", category2.equals(Case.getExpenseCategory(expense2)));
	    assertTrue("Amount1 is not worte in", amount1.equals(Case.getExpenseAmount(expense)));
	    assertTrue("Amount2 is not worte in", amount2.equals(Case.getExpenseAmount(expense2)));
	    assertTrue("Unit1 is not worte in", unit1.equals(Case.getExpenseUnit(expense)));
	    assertTrue("Unit2 is not worte in", unit2.equals(Case.getExpenseUnit(expense2)));
	    assertTrue("Description1 is not worte in", text1.equals(Case.getExpenseDescription(expense)));
	 	assertTrue("Description2 is not worte in", text2.equals(Case.getExpenseDescription(expense2)));
	 
	    

	}

###UC 04.02.01 Test Cases:


    public void testExpenseItems040102(ExpenseItem){
		String[] myStringArray = {"air fare", "ground transport", "vehicle rental", "private automobile", "fuel", "parking", "registration", "accommodation", "meal","supplies"}
		assertTrue("out of option", myStringArray.contains(ExpenseItem.getCategory()));
		 }
	}


###UC 04.03.01 Test Cases:



    public void testExpenseItems040103(ExpenseItem){
	      String[] myStringArray2 = {CAD, USD, EUR, GBP, CHF, JPY, CNY}
	      assertTrue("out of option", myStringArray2.contains(ExpenseItem.getUnit()));
	    }
	}



###UC 04.04.01 Test Cases:
I don't know about this one :(


###UC 04.05.01 Test Cases:



         public void viewExpenseTest() {
                ExpenseActivity activity = ExpenseActivity();
                TextView expenseName = (TextView) activity.findViewById(R.id.ExpenseName);
                TextView expenseDate = (TextView) activity.findViewById(R.id.ExpenseDate);
                TextView expenseCategory = (TextView) activity.findViewById(R.id.ExpenseCategory);
                TextView expenseAmount = (TextView) activity.findViewById(R.id.ExpenseAmount);
                TextView expenseDescrption = (TextView) activity.findViewById(R.id.ExpenseDescrption);
                TextView expenseUnit = (TextView) activity.findViewById(R.id.ExpenseUnit);
                assertNotNull("activity",activity);
                assertNotNull("ExpenseName",expenseName);
                assertNotNull("ExpenseDate",expenseDate);
                assertNotNull("ExpenseCategory",expenseCategory);
                assertNotNull("ExpenseAmount",expenseAmount);
                assertNotNull("ExpenseUnit",expenseUnit);
                assertNotNull("ExpenseDescrption",expenseDescrption);
}



###UC 04.06.01 Test Cases:



     public void editExpenseTest() {
            Date date1= new Date(111);
	        Date date2= new Date(222);
	        String category1 = "aaa";
	        String category2 = "bbb";
	        String text1 = "ccc";
	        String text2 = "ddd";
	        int amount1 = 1;
	        int amount2 = 2;
	        String unit1 ="CAD";
	        String unit2= "USD";
            Expense expense = new Expense(data1, category1, amount1,unit1,text1);
            expense.setDate(data2);
            expense.setCategory(category2);
            expense.setText(amount2);
            expense.setAmount(unit2);
            expense.setUnit(text2);
           
            assertTrue("Date did not change", date2.equals(expense.getDate()));
            assertTrue("Category did not change", category2.equals(expense.getStartCategory()));
            assertTrue("Unit did not change", unit2.equals(expense.getUnit()));
            assertTrue("Amount did not change", amount2.equals(expense.getAmount()));
            assertTrue("Description did not change", text2.equals(expense.getDescription()));
}



###UC 04.07.01 Test Cases:


     public void deleteExpenseTest() {
	  	   Date date1= new Date(111);
	       Date date2= new Date(222);
	       String category1 = "aaa";
           String text1 = "ccc";	   
	       int amount1 = 1;
	       String unit1 ="CAD";
           Expense expense = new Expense(data1, category1, amount1,unit1,text1);
           ExpenseList expenseList = new ExpenseList();
           expenseList.addExpense(expense);
           assertTrue("expense list size isn's big enough",expenseList.size() == 1);
           assertTrue("not created",expenseList.contains(expense));
           claimList.deleteExpense(expense);
           assertTrue("Expense list size isn't small enough",expenseList.size() == 0);
           assertFalse("Test Expense still contained?",expenseList.contains(expense));

}



###UC 04.08.01 Test Cases:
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

<!-- Use Case 07.01.01 -->
<a name="07.01.01"></a> 
### UC 07.01.01 Test Cases:
	public void submitExpenseTest() {
	//assuming Claim claim already has values in it
		claim.submit();
		claim.disableEdit();
		claim.setCurrentStatus("Submitted");
	
		assertTrue("Status not equal to submitted", claim.getCurrentStatus == "Submitted");
		assertFalse("Changes can still be made", findViewById() instanceof EditText);
	}

<!-- Use Case 07.02.01 -->
<a name="07.02.01"></a> 
### UC 07.02.01 Test Cases:
	public void missingValuesTest() {
		if (submit == true){
			for (int i = 0; i < expenseList.size; i++){
				if (expenseList.getItem(i) == null){
					Toast.makeText(this, "Missing values!", Toast.LENGTH_LONG).show();
			}
		}
		}
		
		for (int i = 0; i < expenseList.size; i++){
			assertNotNull("There is an item in expenseList that is null", getItem(i));
		}
	}

<!-- Use Case 07.03.01 -->
<a name="07.03.01"></a> 
### UC 07.03.01 Test Cases:
	public void returnedClaimTest() {
		if (claim.getApproverStatus == "Return"){
			claim.setCurrentStatus("Returned");
		}
		
		assertTrue("Claim status is not equal to approver's updated status", claim.getCurrentStatus.equals(claim.getApproverStatus));
		assertTrue("Changes can still not be made", findViewById() instanceof EditText);
	}

<!-- Use Case 07.04.01 -->
<a name="07.04.01"></a> 
### UC 07.04.01 Test Cases:
	public void approvedClaimTest() {
		if (claim.getApproverStatus == "Approved"){
			claim.setCurrentStatus("Approved");
		}
		
		assertTrue("Claim status not updated", claim.getCurrentStatus.equals(claim.getApproverStatus));
		assertFalse("Still editable", findViewById() instanceof EditText);
	}

<!-- Use Case 07.05.01 -->
<a name="07.05.01"></a> 
### UC 07.05.01 Test Cases:
	public void approverCommentsTest() {
		TextView approverName = (TextView) activity.findViewById(R.id.approverName);
		TextView approverComments = (TextView) activity.findViewById(R.id.approverComments);
		
		assertNotNull("ApproverName",approverName);
		assertNotNull("ApproverComments",approverComments);
	}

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


**the following lists are users cases**
####################################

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

##### Submit Claim
|||
|----:|-----|
|Use Case Name|Submit Claim|	
|User Stories|	US07.01.01; US07.02.01|
|Participating Actors	|user|
|Goal|submit a selected claim to approver in order to approve it, system sends warning if the claim is missing information|
|Trigger|user hit the submit button for a selected claim|	
|Precondition| there exist claims and users selected it|	
|Postcondition| the selected claim sent to approver and waiting for further approve and commonts|
|Basic Flow|
1|user hit the submit button|
2| if claims missing information system send warning to it and ask if he still wants to send it|
3| the claims sent to approver and waiting for approve|	
##### Re-edit Returned Claim
|||
|----:|-----|
|Use Case Name|	Re-edit Returned Claim|
|User Stories|	US07.03.01|
|Participating Actors	| user|
|Goal|	edit the rejected claim|
|Trigger| the approver reject claim with the status of rejected and user is willing to re-edit claim for further approve|
|Precondition|	approver reject claim|
|Postcondition|	the returned claim has been edit|
|Basic Flow|
1|user receive the claim with status of returned|
2|user is able to re-edit the returned claim|	
##### No-edit Approved Claim
|||
|----:|-----|
|Use Case Name|	No-edit Approved Claim|
|User Stories|	US07.04.01|
|Participating Actors	|user|
|Goal|	Prevent user from changing the approved claims|
|Trigger|	Claims are being approved|
|Precondition	|Claims have status of approved|
|Postcondition|	Nothing changes on the approved claims|
|Basic Flow|	User hit the edit button for approved claims and system sent warning information and did nothing to it|
##### View Approver and Comment(s)
|||
|----:|-----|
|Use Case Name|	View Approver and Comment(s)|
|User Stories|	US07.05.01|
|Participating Actors|	user|
|Goal|	see the name of the approver and any comment(s) from the approver on a returned or approved claim|
|Trigger|	User view Approver/Comments button|
|Precondition|	The claims had been approved or returned by approver|
|Postcondition	|User see the name of approver and comments|
|Basic Flow|
1|user hit the see approver and comments button|
2|system display the approverName/Comments view so user can read it|
|Exceptions|
1|the approver did not leave any comments|
1.1| system just display the name of approver|

##### View List Submitted Claim
|||
|----:|-----|
|Use Case Name|	List Submitted Claim|
|User Stories|	US08.01.01; US08.02.01|
|Participating Actors|	Approver|
|Goal|	List the submitted claims(sorted by start date)|
|Trigger|	Approve received the submited claims|
|Precondition|	User submit his claims for approving|
|Postcondition|	Approve can view the submitted cliams(sorted)|
|Basic Flow|
1|System display submitted claim list and approver are able to see it.|
2|approve select the claim and jump into the claim information view|
|Exceptions|	User does not send any claim and system do nothing.|

##### View List Submitted Claim
|||
|----:|-----|
|Use Case Name|	View Submitted Claim|
|User Stories	US08.03.01|
|Participating Actors|	Approver|
|Goal	|Approver can see the the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name|
|Trigger|	Approver select and hit the claim in the submitted list|
|Precondition|	User submit a claim|
|Postcondition|	Approver see the information of a claim|
|Basic Flow|	
1|approver select the claim and hit it|
2| system jumps into the claim information view|
|Exceptions|	User does not send any claim and system do nothing.|
##### List Items of Submitted Claim
|||
|----:|-----|
|Use Case Name|	List Items of Submitted Claim|
|User Stories|	US08.04.01|
|Participating Actors|	Approver|
|Goal|	List all the expenses within the claim|
|Trigger|	Approver hit selected claim|
|Precondition|	Approver have a claim in the claim list|
|Postcondition|	Approver see the list of expense with its information|
|Basic Flow|
1| approver hit selected claim|
2|system display the item within claim with its information|
|Exceptions|	There is no expense in the claim and system do nothing|
##### View Photo of Submitted Claim
|||
|----:|-----|
|Use Case Name|	View Photo of Submitted Claim|
|User Stories|	US08.05.01|
|Participating Actors|	approver|
|Goal|	Allow approver view any attached photographic receipt for an expense item|
|Trigger|	Approver hit view photo button|
|Precondition	|There is a photo within the expense|
|Postcondition|	Approver see the photo|
|Basic Flow|
1| approver hit button of see photo|
2| system diplay the see photo view|
|Exceptions|There is no photo within the expense and system do nothing|
##### Add comment
|||
|----:|-----|
|Use Case Name|	Add comment|
|User Stories|	US08.06.01|
|Participating Actors|	approver|
|Goal|	Add comment to the claim for why he approved or returned the claim|
|Trigger|	Approver hit the add comment button|
|Precondition|	Approver have a comment that wants to add |
|Postcondition|	Comment have been add to the claim|
|Basic Flow|
1|approver hit add comment button|
2|approver write comments for claims|
3|approver hit done button and system return to claim list|
##### Return Claim
|||
|----:|-----|
|Use Case Name|	Return Claim|
User Stories|	US08.07.01|
|Participating Actors|	approver|
|Goal|	return a submitted expense claim that was not approved, denoting the claim status as returned and setting approver's name as the approver for the expense claim|
|Trigger|	Approver hit returned claim button|
|Precondition	|Approver have a claim that wants to return|
|Postcondition|	User receive the claim with returned status and approver’s name and comments|
|Basic Flow|
1|approver hit return claim button for selected claim|
2|system sent the message to user|
3|User receive the claim with returned status and approver’s name and comments|
##### Approve Claim
|||
|----:|-----|
|Use Case Name|	Approve Claim|
User Stories|	US08.08.01|
|Participating Actors|	approver|
|Goal|	return a submitted expense claim that was approved, denoting the claim status as returned and setting approver's name as the approver for the expense claim|
|Trigger|	Approver hit approve claim button|
|Precondition	|Approver have a claim that wants to approve|
|Postcondition|	User receive the claim with approve status and approver’s name and comments|
|Basic Flow|
1|approver hit approve claim button for selected claim|
2|system sent the message to user|
3|User receive the claim with returned status and approver’s name and comments|
##### Approve Claim
|||
|----:|-----|
|Use Case Name|	Offline Use|
|User Stories|	US09.01.01|
|Participating Actors	|user|
|Goal|	 Allow user make and work on expense claims and items while offline, and push application and expense information online once get connectivity|
|Trigger|Connected to internet|
|Precondition|	User have a claims|
|Postcondition|	User can edit claim offline and able to push the claim to approver once connect to the internet.|
|Basic Flow|
1| connect to the internet|
2| system push the claims and itmes with all information to approver|
|Exceptions|	There is no claims in the claim list|