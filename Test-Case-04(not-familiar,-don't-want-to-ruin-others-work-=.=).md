UC 04.01.01 Test Cases:
      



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

UC 04.02.01 Test Cases:


    public void testExpenseItems040102(ExpenseItem){
		String[] myStringArray = {"air fare", "ground transport", "vehicle rental", "private automobile", "fuel", "parking", "registration", "accommodation", "meal","supplies"}
		assertTrue("out of option", myStringArray.contains(ExpenseItem.getCategory()));
		 }
	}


UC 04.03.01 Test Cases:



    public void testExpenseItems040103(ExpenseItem){
	      String[] myStringArray2 = {CAD, USD, EUR, GBP, CHF, JPY, CNY}
	      assertTrue("out of option", myStringArray2.contains(ExpenseItem.getUnit()));
	    }
	}



UC 04.04.01 Test Cases:
###I don't know about this one :(


UC 04.05.01 Test Cases:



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



UC 04.06.01 Test Cases:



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



UC 04.07.01 Test Cases:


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



UC 04.08.01 Test Cases: