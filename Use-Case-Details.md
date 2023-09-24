# Use Case Details <br>

## 4. Title: View menu
Actor: Customer
Scenario:
1. Customer enters the homepage with or without logging in and then clicks on the
“Menu” button.
2. Customer gets redirected to another page containing the whole menu.
3. Customers can browse through the menu to find out different food items.
Exception:
1. Page may not load due to internet issues.
2. Menu items may not appear due to database error.
Precondition:
1. Must have proper internet connection.
2. Page must load completely to view all the items.
Postcondition:
1. Successful: The page loads properly and the menu is presented.
2. Unsuccessful: Due to connection failure, the page is not loaded.
3. Exception: Same page is maintained when reloaded.


## 6. Title: Search
Actor: Customer
Scenario:
1. Customer enters the homepage with or without logging in and then clicks on the
“Menu” button.
2. Customer gets redirected to another page containing the menu and at the top of
the page, there will be a search bar.
3. Customers can type what they want and matching item(s) will appear below.
Exception:
1. Page may not load due to internet issues.
2. Products that do not match with customer’s inputwill now appear.
3. Misspelled items may show an error message.
4. Menu items may not appear due to database error.
Precondition:
1. Must have proper internet connection.
2. Must type the name of the item correctly.
3. Page must load completely to use the search bar.
Postcondition:
1. Successful: The input given is matched and the item(s) are presented.
2. Unsuccessful: Due to name not matching with menu, no item is shown.
3. Exception: Customer misspelled the item name.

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