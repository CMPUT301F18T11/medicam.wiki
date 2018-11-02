# Use Case: Edit Patient Profile (ID: P6)

## Details  

**Participating Actors:**  Patient  
**Goals:**  Patient can edit their profile.  
**Triggers:**  Patient expresses intention to edit their profile information.  
**Preconditions:**  Patient is logged in.    
**Post-conditions:**  Patient profile is modified as per patient's request.  

## Flow  
**Basic Flow:**  
1. Patient indicates they wish to update their contact information.
2. Application navigates to form where Patient can edit their profile.  
3. Patient enters a phone number.
4. Patient enters an email address.
5. Patient submits the form.
6. Application navigates to form where Patient can view their profile. 


**Alternative Flow:**   
3.1.1 Patient indicates they no longer wish to edit their contact information.    
3.1.2 Application navigates to the previous form.  

## Exceptions & Qualities & Constraints
**Exceptions:**  

**Qualities:**  

* The application should guide the user in data entry. 

**Constraints:**  None  

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  View Patient Profile  
**Notes:**  
**Open Issues:**  
**Related User Stories: **  
US 03.02.01  