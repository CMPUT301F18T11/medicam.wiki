# Use Case: Add Patient Assigned (ID: CP2)

## Details  

**Participating Actors:**  Care Provider  
**Goals:**  Care Provider can add to their assigned patients.  
**Triggers:**  Care Provider expresses intent review their add to their assigned patients.  
**Preconditions:**  Care Provider is logged in.    
**Post-conditions:**  Patient is now assigned to a care provider.  

## Flow  
**Basic Flow:**  
1. Care Provider indicates they wish to review assigned patients.  
2. Application navigates to new form where Care Provider can assign new patients.  
3. Care Provider submits the patient’s userid.  
4. Application navigates to new form where they can review their assigned patients.  

**Alternative Flow:**   
3.1 Care Provider submits a short id code instead of a user id.  


## Exceptions & Qualities & Constraints
**Exceptions:**  

3.1.1 Care Provider is notified that the user ID is invalid.  
3.1.2 Care Provider enters a different user ID.  
3.1.3 Care Provider submits the form.  

3.2.1 Care Provider is notified that the user ID is not found.  
3.2.2 Care Provider enters a different user ID.  
3.2.3 Care Provider submits the form.  

3.3.1 Care Provider is notified that the user ID is another care provider.  
3.3.2 Care Provider enters a different user ID.  
3.3.3 Care Provider submits the form.  
 
**Qualities:**  

* Navigation to Patient profiles and problems should be possible from here.

**Constraints:**  None  

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  View Patients Assigned  
**Notes:**  
**Open Issues:**  
**Related User Stores:**  
US 07.01.01  
US 03.06.01