# Use Case: View Patients Assigned (ID: CP2)

## Details  

**Participating Actors:**  Care Provider  
**Goals:**  Care Provider can view their assigned patients.  
**Triggers:**  Care Provider expresses intent review their assigned patients.  
**Preconditions:**  Care Provider is logged in.    
**Post-conditions:**  Care Provider is returned a list of assigned patients.  

## Flow  
**Basic Flow:**  
1. Care Provider indicates they wish to review assigned patients.  
2. Application is brought to form of list of patients currently assigned to them.  


**Alternative Flow:** 

3.1.1 Care Provider may not have any assigned patients. The application should issue a prompt is this is so.

3.2.1 Care Provider may choose to assign a new patient to themselves.
3.2.2 Application navigates to patient assignment form.  

## Exceptions & Qualities & Constraints
**Exceptions:**  

**Qualities:**  

* Navigation to Patient profiles and problems should be possible from here.

**Constraints:**  None  

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  Add Patients Assigned  
**Notes:**  
**Open Issues:**  
