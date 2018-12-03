# Use Case: Create User Profile (ID: C13)

## Details  

**Participating Actors:**  User    
**Goals:**  User can create user profile for themselves.  
**Triggers:**  User expresses intention to create user profile.  
**Preconditions:**  User is not logged in  
**Post-conditions:** User navigates to his/her profile page   

## Flow  
**Basic Flow:**  
1. User indicates they wish to create a new profile.  
2. Application navigates to account creation log in form.  
3. User enters a userid.  
4. User selects the account type.  
5. User may fill out optional account details.  
7. User submits the form.
8. Application navigates to the account profile.    


**Alternative Flow:** 

## Exceptions & Qualities & Constraints
**Exceptions:**  
5.1.1 Application notes an account was found under the input user id.  
5.1.2 User supplies another user id.  
5.1.3 Go to 3.  

5.2.1 Application notes that the user id supplied is too short.
5.2.2 Application communicates this restriction to user.  
5.1.3.Go To 3.

**Qualities:**  

* The application should guide the user in data entry. 

**Constraints:**  
* User does not use a password system.
* User ID must be at least 8 characters long
## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  View Patient Profile  
**Notes:**  
**Open Issues:**  
**Related User Stories:**  