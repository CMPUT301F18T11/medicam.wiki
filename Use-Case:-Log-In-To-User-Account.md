# Use Case: Log In To User Account (ID: C12)

## Details  

**Participating Actors:**  User    
**Goals:**  User can log into account for themselves.  
**Triggers:**  User expresses intention to log in.  
**Preconditions:**  User is not logged in  
**Post-conditions:** User navigates to his/her profile page   

## Flow  
**Basic Flow:**  
1. User indicates they wish to log in  
2. Application navigates to account log in form.  
3. User enters a userid.
4. User submits the form.
5. Application navigates to the account profile.    


**Alternative Flow:** 
3.1 User enters a short id instead.

## Exceptions & Qualities & Constraints
**Exceptions:**  
5.1 Application notes no account was found under the input user id.  
5.2 User supplies another user id.  
5.3 Go to 4.  

**Qualities:**  

* The application should guide the user in data entry. 

**Constraints:**  
* User does not use a password system.

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  View Patient Profile  
**Notes:**  
**Open Issues:**  
**Related User Stories:**  
US 03.01.01  
US 03.01.02  
US 03.01.03  
US 03.04.01  
US 03.05.01  
US 03.06.01