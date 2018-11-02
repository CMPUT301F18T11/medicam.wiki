# Use Case: View Patients Assigned (ID: CP1)

## Details  

**Participating Actors:**  Care Provider  
**Goals:**  Care Provider can view their assigned patients.  
**Triggers:** Application navigates to the assigned patients list.  
**Preconditions:**  Care Provider is logged in.    
**Post-conditions:**  Care Provider is returned a list of assigned patients.  

## Flow  
**Basic Flow:**  
1. Care Provider logs into the application.    
2. Application navigates to the assigned patients list.  
3. Application displays patients assigned to the care provider.    

**Alternative Flow:** 

3.1.1 Care Provider may not have any assigned patients. The list will be visibly empty.    
3.2.1 Care Provider may choose to assign a new patient to themselves.  
3.2.2 Application navigates to patient assignment form.  

## Exceptions & Qualities & Constraints
**Exceptions:**  

**Qualities:**  

* Navigation to Patient profiles and problems should be possible from here.

**Constraints:**  None  

## Relationships
**Includes:** Add Patients Assigned  
**Extends:**  
**Related Artifacts:**    
**Notes:**  
**Open Issues:**  
**Related User Stories:**
US 06.01.01  
