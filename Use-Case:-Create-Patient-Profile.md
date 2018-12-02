# Use Case: Create Patient Profile (ID: P5)

## Details  

**Participating Actors:**  Patient  
**Goals:**  Patient can create a profile for themselves.  
**Triggers:**  Patient expresses intention to create a new profile.  
**Preconditions:**  Patient is not logged in.    
**Post-conditions:**  Patient profile is created.

## Flow  
**Basic Flow:**  
1. Patient indicates they wish to create a new profile.
2. Application can navigate to profile creation form.  
3. Patient enters a userid.
4. Patient enters a phone number.
5. Patient enters an email address.
6. Patient submits the form.
7. Application navigates to newly created patient profile.  



**Alternative Flow:** 


## Exceptions & Qualities & Constraints
**Exceptions:**  

6.1.1 User is prompted their selected UserID is already taken.  
6.1.2 User enters a different userid.  
6.1.3 User submits the form again.  

6.2.1 User is prompted their selected UserID is too short.  
6.2.2 User enters a different userid.  
6.2.3 User submits the form again.  



**Qualities:**  

* The application should guide the user in data entry. 

**Constraints:**  

* UserID must be unique.  
* UserID must be greater than 8 characters.  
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
US 03.01.04  