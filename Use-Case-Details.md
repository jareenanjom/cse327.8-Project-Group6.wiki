# Use Case Details <br>

## 1. Title: Add to cart

**Actor:** Customer<br>

**Scenario:**<br>
1. Customer can add items from the menu to the cart.<br>
2. Customer needs to visit the menu page after login.<br>
3. Customer can select their preferred items by clicking on the items in the menu.<br>
4. Customer can add or remove quantity or items selected in the cart by clicking the "+" and "-" buttons.<br>

**Exception:**<br>
1. The page may not load due to internet issues.<br>
2. Menu items may not appear due to database error.<br>

**Precondition:**<br>
1. Customers must have a proper internet connection.<br>
2. Customer needs to log in to the homepage page to use the "Add to cart" button.<br>

**Postcondition:**<br>
1. Successful: The selected items are successfully added or removed from the cart.<br>
2. Unsuccessful: No items are added to the cart due to connection failure and stay on the menu page.<br>
3. Exception: Same page is maintained when reloaded.<br>

## 2. Title: Checkout

**Actor:** Customer<br>

**Scenario:**<br>
1. Customer can purchase items selected by proceeding to checkout.<br>
2. Customer is shown an order summary, including the items selected, quantity, and total price.<br>
3. Customer can edit quantity from add to cart.<br>
4. Customer needs to input address details.<br>
5. Customer can choose the payment method through cash or card.<br>
6. System will validate payment and address details and provide a unique order number for tracking.<br>

**Exception:**<br>
1. The checkout page may not load due to internet issues.<br>
2. Selected items may not appear due to database error.<br>
3. Inaccurate card information is not accepted.<br>

**Precondition:**<br>
1. Customers must have a proper internet connection.<br>
2. Customer must log in.<br>
3. Checkout will not proceed if no items are added to the cart.<br>

**Postcondition:**<br>
1. Successful: The items are successfully purchased, and a notification is shown with the option to print the payment slip.<br>
2. Unsuccessful: Due to connection failure or inaccurate information, transaction is not completed and stay on the checkout page.<br>
3. Exception: Same page is maintained when reloaded.<br>


## 3. Title: Print payment slip
**Actor:** Customer<br>

**Scenario:**<br>
1. Customer can choose to print the payment slip to keep track of the order details.<br>
2. Customer can click the "Print payment slip" button to generate a printable payment slip containing the order number, itemized costs, and payment information.<br>

**Exception:**<br>
1. The page may not load due to internet issues.<br>
2. Too many requests can result in an error.<br>

**Precondition:**<br>
1. Customers must have a proper internet connection.<br>
2. Customers must be logged in and have completed checkout.<br>

**Postcondition:**<br>
1. Successful: The printable payment slip is successfully generated.<br>
2. Unsuccessful: The slip is not generated due to connection failure and stays on the checkout page.<br>
3. Exception: Same page is maintained when reloaded.<br>

## 4. Title: View menu<br>

**Actor:** Customer<br>

**Scenario:**<br>
1. Customer enters the homepage with or without logging in and then clicks on the
“Menu” button.<br>
2. Customer gets redirected to another page containing the whole menu.<br>
3. Customers can browse through the menu to find out different food items.<br>

**Exception:**<br>
1. Page may not load due to internet issues.<br>
2. Menu items may not appear due to database error.<br>

**Precondition:**<br>
1. Must have proper internet connection.<br>
2. Page must load completely to view all the items.<br>

**Postcondition:**<br>
1. Successful: The page loads properly and the menu is presented.<br>
2. Unsuccessful: Due to connection failure, the page is not loaded.<br>
3. Exception: Same page is maintained when reloaded.<br>


## 5. Title: Search<br>

**Actor:** Customer<br>

**Scenario:**<br>
1. Customer enters the homepage with or without logging in and then clicks on the
“Menu” button.<br>
2. Customer gets redirected to another page containing the menu and at the top of
the page, there will be a search bar.<br>
3. Customers can type what they want and matching item(s) will appear below.<br>

**Exception:**<br>
1. Page may not load due to internet issues.<br>
2. Products that do not match with customer’s inputwill now appear.<br>
3. Misspelled items may show an error message.<br>
4. Menu items may not appear due to database error.<br>

**Precondition:**<br>

1. Must have proper internet connection.<br>
2. Must type the name of the item correctly.<br>
3. Page must load completely to use the search bar.<br>

**Postcondition:**<br>
1. Successful: The input given is matched and the item(s) are presented.<br>
2. Unsuccessful: Due to name not matching with menu, no item is shown.<br>
3. Exception: Customer misspelled the item name.<br>

## 6. Title: View received orders <br>

**Actor:** Staff<br>
**Scenario:**<br>
1. Staff will login to see the received orders.
2. Staff will click on 'View Orders'.
3. If staff wants to accept an order, he will click on 'Accept Order'.
4. Paycheck will be updated.
5. Staff will receive notification that paycheck was updated.
6. If staff wants to decline an order, he will click on 'Decline Order'.
7. Order of the customer will be cancelled.<br>

**Exception:**<br>
1. Handling too many users requests at the same time can slow down server.

**Precondition:**<br>
1. Staff will have internet connectivity.
2. Staff will be registered.
3. Staff will be logged in.

**Postcondition:**<br>
1. Successful: Staff will receive a notification whenever an order is placed.
2. Unsuccessful: Due to network error or heavy traffic, staff cannot see the received orders. Staff can refresh the page or check their internet connectivity.
<br>

## 7. Title: View paycheck <br>

**Actor:** Staff<br>
**Scenario:**<br>
1. Staff will click on 'Paycheck' to see their paychecks.
2. Staff will be able to see their current and all other previous paychecks.
3. Staff will be able to click on 'Print Paycheck' to print their paychecks.

**Exception:**<br>
1. If any updates are made while viewing the paycheck, database error will show up. 

**Precondition:**<br>
1. Staff will have internet connectivity.
2. Staff will be registered.
3. Staff will be logged in.

**Postcondition:**<br>
1. Successful: Staff will receive a notification whenever their paychecks are updated.
2. Unsuccessful: Staff will encounter an error and will return to the main page.<br>


##  8. Title: Create Menu <br>

**Primary Actor:** Manager <br>
**Scenario:** <br>
1. Manager clicks the "Create Menu" option. <br>
2. Manager can add the necessary menu items and their details in the menu. <br>
3. Manager saves the new menu. <br> <br>


**Exception:** <br>

1. Invalid information during menu creation. <br>
2. System experiences technical issues such as database errors or server downtime. <br> <br>

**Preconditions:** <br>

1. The Coffee Shop Management System is operational. <br>
2. Manager is logged into the system with appropriate permissions. <br>
3. Manager has access to the necessary menu items and their details. <br> <br>


**Postconditions:** <br>

1. Successful: A new menu is created and added to the Coffee Shop Management System. <br>
2. Unsuccessful: Stays in the same page, don't create menu showing failure message. <br>
3. Exception: Stays in the same page if possible. <br>


##  9. Title: Delete Menu <br>

**Primary Actor:** Manager <br>
**Scenario:** <br>
1. Manager clicks the "Delete Menu" option. <br>
2. Manager can delete all the items and their details in the menu. <br>
3. Manager confirms the deletion of the menu. <br> <br>

**Exception:** <br>

1. The system experiences technical issues during the menu deletion process, such as database errors or server downtime. <br>
2. Deletion of a menu with active orders. <br>
3. Confirmation cancellation. <br> <br>

**Preconditions:** <br>

1. The Coffee Shop Management System is operational. <br>
2. Manager is logged into the system with appropriate permissions. <br>
3. Existing menu in the system that can be deleted. <br> <br>


**Postconditions:** <br>

1. Successful: Selected menu is permanently deleted from the Coffee Shop Management System. <br>
2. Unsuccessful: Stays in the same page, don't delete menu showing failure message. <br>
3. Exception: Stays in the same page if possible. <br> <br>


## 10. Title: Edit Menu Items <br>

**Actor:** Manager<br>
**Scenario:** <br>
1. Manager can click the option "Edit Menu" <br>
2. Manager can edit and update the item price, name and picture on the menu. <br>
3. Manager can successfully save the updated details. <br> <br>

**Exception:** <br>

1. Wrong inputs will not be accepted or saved. <br> <br>

**Precondition:** <br>

1. Managers have access to the online website. <br>
2. Managers have permission to edit the menu.<br>
3. Must be registered as manager. <br> <br>

**Postcondition:** <br>
1. Successful: The inputs given are saved and updated. <br>
2. Unsuccessful: Due to connection failure or wrong input, the menu is not updated. <br>
3. Exception: Same page is maintained when reloaded. <br> <br>

## 11. Title: Remove/Add Staff Members

**Actor:** Manager <br>
**Scenario:** <br>
1. Manager can click the option "Remove Staff" or "Add Staff". <br>
2. Manager can choose the specific staff member they want to approve/add or remove. <br> <br>

**Exception:** <br>

1. The action may not successfully go through due to connection failure. <br> <br>

**Precondition:** <br>

1. Managers have access to the online website. <br>
2. Managers have permission to add or remove staff members. <br> 
3. Must be registered as manager. <br> <br>

**Postcondition:** <br>
1. Successful: The chosen staff member is successfully added or removed. <br>
2. Unsuccessful: Due to connection failure, the staff member is not added or removed. <br>
3. Exception: Same page is maintained when reloaded. <br>