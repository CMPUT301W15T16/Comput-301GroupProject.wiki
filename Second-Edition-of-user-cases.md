The following use cases are edited by Tiancheng Shen until "Submit Claim" use case.

**the following lists are users cases**

    //US01.01.01
    public void testClaim() {
        String claimName = "test";
        Date startDate = new Date(111);
        Date endDate = new Date(222);
        Claim claim = new Claim(claimName, startDate, endDate);
        assertTrue("claimName is not equal", claimName.equals(claim.getName()));
        assertTrue("Start date is not equal", startDate.equals(claim.getstartDate()));
        assertTrue("End date is not equal", endDate.equals(claim.getendDate()));
    }

    //US01.02.01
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

[Test Code]
(https://github.com/CMPUT301W15T16/Comput-301GroupProject/blob/master/AppTest/src/com/example/team16app/test/ClaimTest.java)

    //US01.03.01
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


##### View a Claim with Details
|||
|----:|-----|
|Use Case Name|View Claim|	
|User Stories|US01.03.01|
|Participating Actors|Claimant|
|Goal|View an expense claim with details|
|Trigger|Long click on the claim|	
|Precondition|Claimant logged on|	
|Postcondition|Device shows details of the claim on screen|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Back button|


[Test Code]
(https://github.com/CMPUT301W15T16/Comput-301GroupProject/blob/master/AppTest/src/com/example/team16app/test/ClaimTest.java)

    //US01.04.01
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


##### Edit a Claim
|||
|----:|-----|
|Use Case Name|Edit Claim|	
|User Stories|US01.04.01|
|Participating Actors|Claimant|
|Goal|Edit a created claim|
|Trigger|Long click on the claim, then click Edit button|	
|Precondition|Claimant logged on|	
|Postcondition|The content of the claim has been updated|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button|
4|Enter the edit page and update|
5|Claimant clicks Save button|
|Exceptions|The claim has been submitted or approved|


[Test Code]
(https://github.com/CMPUT301W15T16/Comput-301GroupProject/blob/master/AppTest/src/com/example/team16app/test/ClaimTest.java)

    //US01.05.01
    public void deleteClaimTest() {
        String claimName = "test";
        Date startDate = new Date(111);
        Date endDate = new Date(222);
        Claim claim = new Claim(claimName, startDate, endDate);
        ClaimList claimList = new ClaimList();
        claimList.addClaim(claim);
        assertTrue("claim list size isn's big enough",claimList.size() == 1);
        assertTrue("",claimList.contains(claim));
        claimList.deleteClaim(claim);
        assertTrue("claim list size isn't small enough",claimList.size() == 0);
        assertFalse("Test Claim still contained?",claimList.contains(claim));
    }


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
|Trigger|Once claimant save his edit|	
|Precondition|At least one created claim|	
|Postcondition|Data is persistent once claimant click save button. Even after restarting the app|
|Basic Flow|
1|Claimant creates at least one claim|
2|Claimant quits the app|
3|Claimant clicks the app|
4|Device shows home page|

<!-- Use Case 01.06.01 -->
<a name="01.06.01"></a> 
##### UC 01.06.01 Test Cases:
    //Edited by Tiancheng Shen
    public void SaveClaimTest(){
        Activity activity = getActivity();
        Claim claim = new Claim();S
        claim.getName("A");
        claim.setStartDate(new Date(123));
        claim.setEndDate(new Date(321));
        claim.addDestination("B");
        claim.setReason("C");
        activity.finish();
        activity.recreate();
        assertEquals("Name saved", claim.getName(), "A");
        assertEquals("Start date saved", claim.getStartDate(), new Date(123));
        assertEquals("End date saved", claim.getEndDate(), new Date(321));
        assertEquals("Destination saved", claim.getDestination(), "B");
        assertEquals("Reason saved", claim.getReason(), "C");
    }

##### Attach a Geolocation to a Destination
|||
|----:|-----|
|Use Case Name|Attach Geolocation|	
|User Stories|US01.07.01|
|Participating Actors|Claimant|
|Goal|Attach a geolocation|
|Trigger|Enter the edit page, then click attach geo button|	
|Precondition|At least one created claim, which is not submitted or approved|	
|Postcondition|The geolocation has been added to the destination|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks Attach Geo button|
|Exceptions|The claim has been submitted or approved|

##### View the Claim List
|||
|----:|-----|
|Use Case Name|List Claim|	
|User Stories|US02.01.01|
|Participating Actors|Claimant|
|Goal|See a list of claims with details|
|Trigger|After log on and there is at least one claim|	
|Precondition|At least one created claim|	
|Postcondition|See a list of claims with details|
|Basic Flow|
1|Claimant logs on|
2|Claimant has at least one claim|
3|Device shows claim list|

<!-- Use Case 02.01.01 -->
<a name="02.01.01"></a> 
##### UC 02.01.01 Test Cases:
    //Edited by Tiancheng Shen
    public void ListClaimTest(){
        ClaimList claimlist = new ClaimList();
        int claimcount = claimlist.getClaimCount();
        Claim claim = new Claim(null);
        claimlist.getclaim(claim);
        assertTrue("List works", claim.equals(claimlist.getclaim(claimcount)));
    }

##### View the Sorted Claim List
|||
|----:|-----|
|Use Case Name|List Sorted Claim|	
|User Stories|US02.02.01|
|Participating Actors|Claimant|
|Goal|See a list of claims with details sorted by starting date|
|Trigger|After log on and there is at least one claim|	
|Precondition|At least one created claim|	
|Postcondition|See a list of claims with details sorted by starting date|
|Basic Flow|
1|Claimant logs on|
2|Claimant has at least one claim|
3|Device shows claim list|

<!-- Use Case 02.02.01 -->
<a name="02.02.01"></a> 
##### UC 02.02.01 Test Cases:
    //Edited by Tiancheng Shen
    public void ListSortTest(){
        ClaimList claimlist = new ClaimList();
        int claimcount = claimlist.getClaimCount();
        if (claimcount > 1) {
            Date date1 = claimlist.getclaim(0).getStartDate();
            Date date2 = claimlist.getclaim(1).getStartDate();
            for (int i=1; i<claimcount; i++) {
                assertTrue("Claim sorts right", date1.before(date2));
                date1 = date2;
                date2 = claimlist.getclaim(i).getStartDate();
            }
        }
    }

##### Claim Color Code by the Distance
|||
|----:|-----|
|Use Case Name|Claim Color|	
|User Stories|US02.03.01|
|Participating Actors|Claimant|
|Goal|Claims for distant travel can be distinguished from claims for nearby travel|
|Trigger|After log on and there is at least one claim|	
|Precondition|At least one created claim|	
|Postcondition|The list of expense claims have each claim color code by the distance of its first destination geolocation to my home geolocation|
|Basic Flow|
1|Claimant logs on|
2|Claimant has at least one claim|
3|Claim list has different color code|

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

<!-- Use Case 03.01.01 -->
<a name="03.01.01"></a> 
##### UC 03.01.01 Test Cases:
    //Edited by Tiancheng Shen
    public void AddTagTest() {
        TagList taglist = new TagList();
        String Tag = "A";
        taglist.addTag(Tag);
        assertTrue("Tag added", Tag.equals(taglist.getTag()));
    }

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

<!-- Use Case 03.02.01 -->
<a name="03.02.01"></a> 
##### UC 03.02.01 Test Cases:
    //Edited by Tiancheng Shen
    public void ManageTagTest() {
        TagList taglist = new TagList;
        // rename tag
        String Tag1 = "B";
        String Tag2 = "C";
        taglist.addTag(Tag1);
        taglist.renameTag(Tag1,Tag2);
        assertFalse("Old tag deleted", Tag1.equals(taglist.getTag()));
        assertTrue("Tag renamed", Tag2.equals(taglist.getTag()));
        // delete tag 
        String Tag3 = "C";
        taglist.addTag(Tag3);
        taglist.deleteTag(Tag3);
        assertFalse("Tag deleted", Tag3.equals(taglist.getTag()));
    }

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
1|Claimant selects a tag from tag list|
2|Claimant clicks on Search by Tags button|

<!-- Use Case 03.03.01 -->
<a name="03.03.01"></a> 
##### UC 03.03.01 Test Cases:
    //Edited by Tiancheng Shen
    public void FilterByTagTest(){
        TagList taglist = new TagList();
        Claim claim = new Claim();
        ClaimList claimlist = new ClaimList();
        taglist.addTag("D");S
        String filter = "D";
        int tagCount = taglist.getTagCount();
        for (int i=0; i<tagCount; i++){
            if (filter==taglist.getTagPosition(i)){
                claimlist.add(claim);
            }
        }
        assertTrue("Filter works", claim.equal(claimlist.getClaim()));
    }

##### Add an Expense Item to a Claim
|||
|----:|-----|
|Use Case Name|Add Item|	
|User Stories|US04.01.01|
|Participating Actors|Claimant|
|Goal|Add an expense item with details to a claim|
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

    //Edit By qtan 
    public void testItemItems040101(){
    //Data initial
           Item Item = Case.newItem();
           Item Item2 =Case.newItem();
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
           //Add 2 different Item in one Claim Case
           Case.addItemDate(Item,date1);
           Case.addItemDate(Item2,date2);
           Case.addItemCategory(Item,category1);
           Case.addItemCategory(Item2,category2);
           Case.addItemDescription(Item,text1);
           Case.addItemDescription(Item2,text2);
           Case.addItemAmountSpent(Item,amount1);
           Case.addItemAmountSpent(Item2,amount2);
           Case.addItemUnit(Item,unit1);
           Case.addItemUnit(Item2,unit2);
           //test if it is work
           assertTrue("Date1 is not wrote in", date1.equals(Case.getItemDate(Item)));
           assertTrue("Date2 is not wrote in", date2.equals(Case.getItemDate(Item2)));
           assertTrue("Category1 is not worte in", category1.equals(Case.getItemCategory(Item)));
           assertTrue("Category2 is not worte in", category2.equals(Case.getItemCategory(Item2)));
           assertTrue("Amount1 is not worte in", amount1.equals(Case.getItemAmount(Item)));
           assertTrue("Amount2 is not worte in", amount2.equals(Case.getItemAmount(Item2)));
           assertTrue("Unit1 is not worte in", unit1.equals(Case.getItemUnit(Item)));
           assertTrue("Unit2 is not worte in", unit2.equals(Case.getItemUnit(Item2)));
           assertTrue("Description1 is not worte in", text1.equals(Case.getItemDescription(Item)));
           assertTrue("Description2 is not worte in", text2.equals(Case.getItemDescription(Item2)));
      }
##### Select a Specific Category
|||
|----:|-----|
|Use Case Name|Select Category|	
|User Stories|US04.02.01|
|Participating Actors|Claimant|
|Goal|Select category from the category list|
|Trigger|Enter the claim edit page, then click View/Add Expense button, then click Add Expense button|	
|Precondition|At least one created claim|	
|Postcondition|A specific category is selected|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant clicks Add Expense button|
6|Claimant selects a category from the category list|
7|Claimant clicks Update button|
|Exception|The claim has been submitted or approved|    
     //qtan
     //UC 04.02.01 Test Cases:
     //make sure the category is one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies
    public void testItemItems040102(Item item){
        String[] myStringArray = {"air fare", "ground transport", "vehicle rental", "private automobile", "fuel", "parking", "registration", "accommodation", "meal","supplies"}
        assertTrue("out of option", myStringArray.contains(item.getCategory()));
}

##### Select a Specific Currency
|||
|----:|-----|
|Use Case Name|Select Currency|	
|User Stories|US04.03.01|
|Participating Actors|Claimant|
|Goal|Select currency from the currency list|
|Trigger|Enter the claim edit page, then click View/Add Expense button, then click Add Expense button|	
|Precondition|At least one created claim|	
|Postcondition|A specific currency is selected|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant clicks Add Expense button|
6|Claimant selects a currency from the currency list|
7|Claimant clicks Update button|
|Exception|The claim has been submitted or approved|  
     //qtan
     //UC 04.03.01 Test Cases:
     //make sure the currency is one of CAD, USD, EUR, GBP, CHF, JPY, or CNY
    public void testItemItems040103(Item item){
        String[] myStringArray2 = {CAD, USD, EUR, GBP, CHF, JPY, CNY}
        assertTrue("out of option", myStringArray2.contains(item.getUnit()));
    }
##### Add a Flag to an Expense Item
|||
|----:|-----|
|Use Case Name|Add Flag|	
|User Stories|US04.04.01|
|Participating Actors|Claimant|
|Goal|Add a flag to an expense item with an incompleteness indicator|
|Trigger|Enter the claim edit page, then click View/Add Expense button, then click Add Expense button,there is an AddFlag button|	
|Precondition|A claim with At least one expense item|	
|Postcondition|A flag is added to an expense item to indicate incompleteness|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant clicks Add Expense button|
6|Claimant clicks AddFlag button|
7|Claimant clicks Update button|
|Exception|The claim has been submitted or approved|  
        
    //qtan
    //UC 04.04.01 Test Case: create a new expense item and add/delete flag, then test if we can get the flag
    public void testAddFlag() {
        // create an expense
        ItemList itemList = new ItemList;
        String ItemName = "aaa";
        Item Flagtest = new Item(ItemName);
        itemList_.addItem(Flagtest);
        Flagtest.setDate("111");
        Flagtest.setCategory("bbb");
        Flagtest.setAmount(1);
        Flagtest.setCurrency("CAD");
        Flagtest.setDescription("ccc");
        Item expense = new Item(expenseName);
        //to add a flag then test if the project add it
        Flagtest.addFlag();
        assertTrue("no flag added",Flagtest.getFlag());
        //to delete that flag if it is added and test if we delete it
        Flagtest.deleteFlag();
        assertFalse("cant delete",Flagtest.getFlag());
    }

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

    //qtan
    //UC 04.05.01 Test Cases: view an Item item and its details
    public void viewItemTest() {
        ItemActivity activity = ItemActivity();
        TextView ItemName = (TextView) activity.findViewById(R.id.ItemName);
        TextView ItemDate = (TextView) activity.findViewById(R.id.ItemDate);
        TextView ItemCategory = (TextView) activity.findViewById(R.id.ItemCategory);
        TextView ItemAmount = (TextView) activity.findViewById(R.id.ItemAmount);
        TextView ItemDescrption = (TextView) activity.findViewById(R.id.ItemDescrption);
        TextView ItemUnit = (TextView) activity.findViewById(R.id.ItemUnit);
        assertNotNull("no activity",activity);
        assertNotNull("no ItemName",ItemName);
        assertNotNull("no ItemDate",ItemDate);
        assertNotNull("no ItemCategory",ItemCategory);
        assertNotNull("no ItemAmount",ItemAmount);
        assertNotNull("no ItemUnit",ItemUnit);
        assertNotNull("no ItemDescrption",ItemDescrption);
    }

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

    //qtan
    //UC 04.06.01 Test Cases:
    //make sure the edit works
    public void editItemTest() {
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
        Item Item = new Item(data1, category1, amount1,unit1,text1);
        Item.setDate(data2);
        Item.setCategory(category2);
        Item.setText(amount2);
        Item.setAmount(unit2);
        Item.setUnit(text2);
        assertTrue("Date did not change", date2.equals(Item.getDate()));
        assertTrue("Category did not change", category2.equals(Item.getStartCategory()));
        assertTrue("Unit did not change", unit2.equals(Item.getUnit()));
        assertTrue("Amount did not change", amount2.equals(Item.getAmount()));
        assertTrue("Description did not change", text2.equals(Item.getDescription()));
    }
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

    //qtan
    //UC 04.07.01 Test Cases
    //make sure the delete works (EXOENSE ITEM LIST)
    public void deleteItemTest() {
        Date date1= new Date(111);
        Date date2= new Date(222);
        String category1 = "aaa";
        String text1 = "ccc";
        int amount1 = 1;
        String unit1 ="CAD";
        Item item = new item(data1, category1, amount1,unit1,text1);
        ItemList itemList = new ItemList();
        ItemList.addItem(item);
        assertTrue("Item list size isn's big enough",ItemList.size() == 1);
        assertTrue("not created",ItemList.contains(item));
        claimList.deleteItem(item);
        assertTrue("Item list size isn't small enough",ItemList.size() == 0);
        assertFalse("Test Item still contained?",ItemList.contains(item));
    }

##### Minimal Required Navigation in the User Interface
|||
|----:|-----|
|Use Case Name|Minimal Navigation|	
|User Stories|US04.08.01|
|Participating Actors|Claimant|
|Goal|Check if we can enter an expense item within 2-4 button presses|
|Trigger|Enter the claim edit page, then click View/Add Expense button, then long click on an item|	
|Precondition|A claim with At least one expense item|	
|Postcondition|Enter an expense item within 2-4 button presses|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on an item|
6|Device shows details of the item on screen|    

//qtan  
//UC 04.08.01  
// we can test it by select the Claimant after log in as "claimant"  
//then select an claim by clicking to selcet the ItemList  
//to see if it is work  
//Specified operation in story board  

##### Attach a Geolocation to an Expense Item
|||
|----:|-----|
|Use Case Name|Attach Geolocation (Item)|	
|User Stories|US04.09.01|
|Participating Actors|Claimant|
|Goal|Record where an expense was incurred|
|Trigger|Long click on an expense item, then click Edit button, then click Attach Geo button|	
|Precondition|At least one created item|	
|Postcondition|A geolocation has been attached to an expense item|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows details of the claim on screen|
3|Claimant clicks Edit button and enter the edit page|
4|Claimant clicks View/Add Expense button|
5|Claimant long clicks on an item|
6|Device shows details of the item on screen|
7|Claimant clicks Edit button|
8|Claimant clicks Attach Geo button|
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
2|Device shows details of the claim on screen, which includes item list|

<!-- Use Case 05.01.01 -->
<a name="05.01.01"></a> 
##### UC 05.01.01 Test Cases:
        public void SubmittedItemsTest() {
            // init the controller
            ItemListController list = new ItemListController();
            // set all values
            Item item = new Item();
            item.getStartDate(20121212);
            item.getEndDate(20130101);
            item.getCatagory("Meal");
            item.getName("approver test");
            item.getCurrency("EUR");
            item.getCost(1000);
            item.addDescribtion("test comment");
            ItemListController test_con = new ItemListController();
            test_con.add(item);
            Item output = list.get(0);
		
            // do the test
            assertEquals("start date not same",item.getStartDate(0),output.getStartDate(0));
            assertEquals("end date not same",item.getEndDate(0),output.getEndDate(0));
            assertEquals("catagory not same",item.getCatagory(null),output.getCatagory(null));
            assertEquals("name not same",item.getName,output.getName);
            assertEquals("currenty is not same",item.getCurrency("CYN"),output.getCurrency("CYN"));
            assertEquals("cost not same",item.getCost(0),output.getCost(0));
            assertEquals("Describtion not equal","hello world",Item.getDescribtion());
        }
	
        public void ViewPhotoTest() {
            ClaimantItemListActivity activity = getActivity();
            ImageButton view = (Button) activity.findViewById(R.id.photograph);
            ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),view);
            assertNotNull("not empty",view.getDrawable());
            assertTrue(View.VISIBLE == view.getVisibility());
        }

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

<!-- Use Case 06.04.01 -->
<a name="06.04.01"></a> 
##### UC 06.04.01 Test Cases:
    public class Sizeoverlimit {
        //case 06-0401
        //make sure the size of the image file is below 65536 bytes
        public void testLargeBitmap(){
            Bitmap img = Bitmap.createBitmap(1000, 1000, Bitmap.Config.ARGB_8888 );
            Claim claim = new Claim("test", new Date(111), new Date(222));		
            claim.addReceipt(img);
            Bitmap result = claim.getReceipt();
            if(result.getByteCount() > 65536){
                fail("over the limit");
            }
            assertFalse("", img == result);
        }
    }

    //US06.02.01
    public void viewReceiptTest(){
        Item photo = new Item("photo");
        assertTrue("Photo exist!!",photo.getPhoto() != null);
    }


##### View the Photo of the Receipt of the Item
|||
|----:|-----|
|Use Case Name|View Photo|	
|User Stories|US06.02.01|
|Participating Actors|Claimant|
|Goal|View the photo of receipt of an item|
|Trigger|Long click on an expense item|	
|Precondition|At least one created item with a photo|	
|Postcondition|Device shows a photo|
|Basic Flow|
1|Claimant long clicks on a claim|
2|Device shows photos else show no photo available|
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

<!-- Use Case 06.03.01 -->
<a name="06.03.01"></a> 
##### UC 06.03.01 Test Cases:
    //Edited by Tiancheng Shen
    public void DeletePhotoTest(){
        Item photo = new Item("A");
        photo.addPhoto();
        photo.deletePhoto();
        assertFalse("Photo deleted", photo.getPhoto().equals("A"));
    }

The following use cases are edited by Di Meng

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

<!-- Use Case 07.01.01 -->
<a name="07.01.01"></a> 
##### UC 07.01.01 Test Cases:
    public void submitExpenseTest() {
        //assuming Claim claim already has values in it
        claim.submit();
        claim.disableEdit();
        claim.setCurrentStatus("Submitted");
		
        assertTrue("Status not equal to submitted", claim.getCurrentStatus == "Submitted");
        assertFalse("Changes can still be made", findViewById() instanceof EditText);
        }
        /*This code below is adapted from http://developer.android.com/guide/topics/ui/controls/text.html*/
        EditText editText = (EditText) findViewById(R.id.search);
        editText.setOnEditorActionListener(new OnEditorActionListener() {
            @Override
            public boolean onEditorAction(TextView v, int actionId, KeyEvent event) {
                boolean handled = false;
                if (actionId == EditorInfo.IME_ACTION_SUBMIT) {
                    disableEdit(); /*check this page for view only text: 
                    http://developer.android.com/reference/android/widget/TextView.html */
                    handled = true;
                }
                return handled;
            }
        });

        //US07.02.01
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

<!-- Use Case 07.03.01 -->
<a name="07.03.01"></a> 
##### UC 07.03.01 Test Cases:
    public void returnedClaimTest() {
        if (claim.getApproverStatus == "Return"){
            claim.setCurrentStatus("Returned");
        }
			
        assertTrue("Claim status is not equal to approver's updated status", claim.getCurrentStatus.equals(claim.getApproverStatus));
        assertTrue("Changes can still not be made", findViewById() instanceof EditText);
    }

##### No-edit Approved Claim
|||
|----:|-----|
|Use Case Name|	No-edit Approved Claim|
|User Stories|	US07.04.01|
|Participating Actors	|user|
|Goal|	Prevent user from changing the approved claims|
|Trigger|	Claims are being approved|
|Precondition	|Claims have status of approved|01|
|Postcondition|	Nothing changes on the approved claims|
|Basic Flow|	User hit the edit button for approved claims and system sent warning information and did nothing to it|

<!-- Use Case 07.04.01 -->
<a name="07.04.01"></a> 
##### UC 07.04.01 Test Cases:
    public void approvedClaimTest() {
        if (claim.getApproverStatus == "Approved"){
            claim.setCurrentStatus("Approved");
        }
			
        assertTrue("Claim status not updated", claim.getCurrentStatus.equals(claim.getApproverStatus));
        assertFalse("Still editable", findViewById() instanceof EditText);
    }

##### View Approver and Comment(s)
|||
|----:|-----|
|Use Case Name|	View Approver and Comment(s)|
|User Stories|	US07.05.01|
|Participating Actors|	user|
|Goal|	see the name of the approver and any comment(s) from the approver on a returned or approved claim sorted by date|
|Trigger|	user click the approved or returned claim to see detail|
|Precondition|	The claims had been approved or returned by approver|
|Postcondition	|User see the name of approver and comments|
|Basic Flow|
1|user hit the see approver and comments button|
2|system display the approverName/Comments view so user can read it|
[test code for case 08]
(https://github.com/CMPUT301W15T16/Comput-301GroupProject/blob/master/AppTest/src/com/example/team16app/test/Case8Test.java)

<!-- Use Case 07.05.01 -->
<a name="07.05.01"></a> 
##### UC 07.05.01 Test Cases:
    public void approverCommentsTest() {
        if (claim.getApproverStatus == "Approved" || claim.getApproverStatus == "Returned"){
            TextView approverName = (TextView) activity.findViewById(R.id.approverName);
            TextView approverComments = (TextView) activity.findViewById(R.id.approverComments);
				
            assertNotNull("ApproverName",approverName);
            if (approverComments){
                assertNotNull("ApproverComments",approverComments);}		
        }
    }

##### View List Submitted Claim
|||
|----:|-----|
|Use Case Name|	List Submitted Claim|
|User Stories|	US08.01.01; US08.02.01|
|Participating Actors|	Approver|
|Goal|	List the submitted claims(sorted by start date with ascending order)|
|Trigger|	approver open app and receive the sbumited claims from claimant|
|Precondition|	User submit his claims for approving|
|Postcondition|	Approve can view the submitted cliams(sorted)|
|Basic Flow|
1|System display submitted claim list and approver are able to see it.|
2|approve select the claim and jump into the claim information view|
|Exceptions|	User does not send any claim and system do nothing.|

<!-- Use Case 08.01.01 -->
<a name="08.01.01"></a> 
##### UC 08.01.01 Test Cases:
    //US08.01.01 & US08.06.01
    public void SubmittedClaimsTest() {
        // init the controller
        ClaimListController list = new ClaimListController();
        // set all values
        Claim claim = new Claim();
        claim.getStartDate(20121212);
        claim.getEndDate(20130101);
        claim.getStatus("submit");
        claim.getName("approver test");
        claim.addDestination("Beijing");
        claim.getCurrency("EUR");
        claim.getCost(1000);
        claim.addComment("test comment");
        ClaimListController test_con = new ClaimListController();
        test_con.add(claim);
        Claim output = list.get(0);
		
        // do the test
        assertEquals("start date not same",claim.getStartDate(0),output.getStartDate(0));
        assertEquals("end date not same",claim.getEndDate(0),output.getEndDate(0));
        assertEquals("status not same",claim.getStatus,output.getStatus(null));
        assertEquals("name not same",claim.getName,output.getName);
        assertEquals("destination not same",claim.getDestination,output.getDestination());
        assertEquals("total not same",claim.getCurrency(),output.getCurrency());
        assertEquals("currency not same",claim.getCurrency(),output.getCurrency());
        assertEquals("cost not same",claim.getCost(0),output.getCost(0));
        assertEquals("comment not equal","hello world",claim.getComment());
    }
	
    //US08.02.01 check if the claim is sorted in approver's list
    public void SortClaimTest() {
        // Populate the claim controller
        Claim a = new Claim(null);
        Claim b = new Claim(null);
        // Set the dates for 2 dates
        a.getStartDate(1);
        b.getStartDate(2);
        // Create the controller, add the claims to the controller
        ClaimListController test = new ClaimListController();
        test.add(b);
        test.add(a);
        assertTrue("not sorted",test.get(0).getStartDate()<=test.get(1).getStartDate());
    }

##### View List Submitted Claim
|||
|----:|-----|
|Use Case Name|	View Submitted Claim|
|User Stories|US08.03.01|
|Participating Actors|	Approver|
|Goal	|Approver can see the the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name|
|Trigger|	Approver select and hit the claim in the submitted list|
|Precondition|	User submit a claim|
|Postcondition|	Approver see the information of a claim|
|Basic Flow|	
1|approver select the claim and hit it|
2| system jumps into the claim information view|
|Exceptions|	User does not send any claim and system do nothing.|

<!-- Use Case 08.03.01 -->
<a name="08.03.01"></a> 
##### UC 08.03.01 & US 08.04.01 Test Cases:
    //US08.03.01 & US08.04.01  approver can see the details of submitted claims
    public void SubmittedClaimDetailsTest() {
        ApproverClaimListActivity activity = getActivity();
        ListView view = (ListView) activity.findViewById(R.id.claimlistview);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),view);
        ClaimList test = new ClaimList();
        Item item = new Item("car",2012,"transpotation","USD",20000);
        Claim claim = new Claim(item);
        assertTrue("expense is not in claim",claim.contains(item));
    }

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
|User Stories|US08.05.01|
|Participating Actors|	approver|
|Goal|	Allow approver view any attached photographic receipt for an expense item|
|Trigger|	Approver hit view photo button|
|Precondition	|There is a photo within the expense|
|Postcondition|	Approver see the photo|
|Basic Flow|
1| approver hit button of see photo|
2| system diplay the see photo view|
|Exceptions|There is no photo within the expense and system do nothing|

<!-- Use Case 08.05.01 -->
<a name="08.05.01"></a> 
##### UC 08.05.01 Test Cases:
    public void VeiwPhotoTest() {
        ApproverClaimListActivity activity = getActivity();
        ImageButton view = (Button) activity.findViewById(R.id.photograph);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),view);
        assertNotNull("not empty",view.getDrawable());
        assertTrue(View.VISIBLE == view.getVisibility());
    }

##### Add comment
|||
|----:|-----|
|Use Case Name|	Add comment|
|User Stories|	US08.06.01|
|Participating Actors|	approver|
|Goal|provide accounting details for a payments|
|Trigger|	Approver hit the add comment button|
|Precondition|	Approver have a comment that wants to add and the claim is not been approved|
|Postcondition|	Comment have been add to the claim|
|Basic Flow|
1|approver hit add comment button|
2|approver write comments for claims|
3|approver hit done button and system return to claim list|

<!-- Use Case 08.06.01 -->
<a name="08.06.01"></a> 
##### UC 08.06.01 Test Cases:
    //US08.01.01 & US08.06.01
    public void SubmittedClaimsTest() {
        // init the controller
        ClaimListController list = new ClaimListController();
        // set all values
        Claim claim = new Claim();
        claim.getStartDate(20121212);
        claim.getEndDate(20130101);
        claim.getStatus("submit");
        claim.getName("approver test");
        claim.addDestination("Beijing");
        claim.getCurrency("EUR");
        claim.getCost(1000);
        claim.addComment("test comment");
        ClaimListController test_con = new ClaimListController();
        test_con.add(claim);
        Claim output = list.get(0);
		
        // do the test
        assertEquals("start date not same",claim.getStartDate(0),output.getStartDate(0));
        assertEquals("end date not same",claim.getEndDate(0),output.getEndDate(0));
        assertEquals("status not same",claim.getStatus,output.getStatus(null));
        assertEquals("name not same",claim.getName,output.getName);
        assertEquals("destination not same",claim.getDestination,output.getDestination());
        assertEquals("total not same",claim.getCurrency(),output.getCurrency());
        assertEquals("currency not same",claim.getCurrency(),output.getCurrency());
        assertEquals("cost not same",claim.getCost(0),output.getCost(0));
        assertEquals("comment not equal","hello world",claim.getComment());
    }

##### Return Claim
|||
|----:|-----|
|Use Case Name|	Return Claim|
User Stories|	US08.07.01|
|Participating Actors|	approver|
|Goal|	provide accounting details for a payment|
|Trigger|	Approver hit returned claim button|
|Precondition	|Approver have a claim that wants to return and the claim is not been approved|
|Postcondition|	User receive the claim with returned status and approver’s name and comments|
|Basic Flow|
1|approver hit return claim button for selected claim|
2|system sent the message to user|
3|User receive the claim with returned status and approver’s name and comments|

<!-- Use Case 08.07.01 -->
<a name="08.07.01"></a> 
##### UC 08.07.01 & UC 08.08.01 Test Cases:
    //US08.07.01 & US08.08.01 approver return or approve claims and display his name so that user can see its status and name
    public void ReturnClaimTest() {
        Claim claim = new Claim(null);
        claim.getStatus("returned");
        claim.getApprover("test approver");
        AssertTrue("approvers don't match",claim.getApprover("Leon"),"test approver");
        AssertTrue("claim is not returned",claim.getStatus("submitted"),"returned");	
    }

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
##### Ensure claimant cannot approve a claim
|||
|----:|-----|
|Use Case Name|	Approve Claim|
User Stories|	US08.09.01|
|Participating Actors|	approver/claimant|
|Goal|ensure Approver cannot return or approve an expense claim for which he login as a claimant|
|Trigger| Approver login claimant account|
|Precondition	|user have same acount which has both approver and claimant, and login as a claimant|
|Postcondition|	system did nothing as give warning|
|Basic Flow|
1|user has both claimant and approver in the same account and log in as claimant|
2|user try to approve a claim|
3|system did nothing change and give warning to user|

##### Approve Claim
|||
|----:|-----|
|Use Case Name|	Offline Use|
|User Stories|	US09.01.01|
|Participating Actors	|user|
|Goal|	 Allow user make and work on expense claims and items while offline, and push application and expense information online once get connectivity|
|Trigger|Connected to internet|
|Precondition|	User have a claims|
|Postcondition|	User can edit claim offline and able to push the claim to approver once connect to the internet.The status of submmited claim will be cancelled once submitted to approver|
|Basic Flow|
1| connect to the internet|
2| system push the claims and itmes with all information to approver|
3| the status of the submitted claim will be cancelled|
|Exceptions|	There is no claims in the claim list|

<!-- Use Case 09.01.01 -->
<a name="09.01.01"></a> 
##### UC 09.01.01 & UC 08.08.01 Test Cases:
    public class Case9Test extends TestCase {
        ClaimListController list = new ClaimListController();
        // set all values
        Claim claim = new Claim();
        claim.getStartDate(20121212);
        claim.getEndDate(20130101);
        claim.getStatus("submit");
        claim.getName("approver test");
        claim.addDestination("Beijing");
        claim.getCurrency("EUR");
        claim.getCost(1000);
        claim.addComment("test comment");
        ClaimListController test_con = new ClaimListController();
        test_con.add(claim);
        Claim output = list.get(0);

        public void OffLineTest()
        {
            boolean x = isNetworkAvailable();
            if(x == true)S
            {
                assertEquals("claim not equals",claim,output);
            }
        }
        // check if the internet is Available
        private boolean isNetworkAvailable() {
            ConnectivityManager connectivityManager = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
            NetworkInfo activeNetworkInfo = connectivityManager.getActiveNetworkInfo();
            return activeNetworkInfo != null && activeNetworkInfo.isConnected();
        }
    }

##### Set Home Geolocation
|||
|----:|-----|
|Use Case Name|Set Home Geolocation|
|User Stories|US10.01.01|
|Participating Actors|claimant|
|Goal|Set user's home geolocation|
|Trigger|Click GPS Setting on the upper right corner|
|Precondition|Claimant log on|
|Postcondition|Home geolocation has been setted|
|Basic Flow|
1|Claimant log on|
2|Click GPS Setting on the upper right corner|
3|Click Home Geolocation Setting button|
4|Set geolocation|

##### Specify a Geolocation
|||
|----:|-----|
|Use Case Name|Specify a Geolocation|
|User Stories|US10.02.01|
|Participating Actors|claimant|
|Goal|Specify a geolocation assisted by my mobile device or manually using a map|
|Trigger|Click GPS Setting on the upper right corner, then click Open Map|
|Precondition|Claimant log on|
|Postcondition|Specify a geolocation or manually using a map working fine|
|Basic Flow|
1|Claimant log on|
2|Click GPS Setting on the upper right corner|
3|Click Open Map button|

##### View Attached Geolocation
|||
|----:|-----|
|Use Case Name|View Attached Geolocation|
|User Stories|US10.03.01|
|Participating Actors|claimant|
|Goal|View attached geolocation using a map|
|Trigger|Click GPS Setting on the upper right corner, then click Open Map, then click show attached geolocation|
|Precondition|Claimant log on|
|Postcondition|Attached geolocation showed on the map|
|Basic Flow|
1|Claimant log on|
2|Click GPS Setting on the upper right corner|
3|Click Open Map button|
4|Click Show Attached Geolocation button|