# Use Case: View A Problem (ID: C6)

## Details  

**Participating Actors:** Patient    
**Goals:**  Patient is returned the details related to their selected problem.  
**Triggers:**  The patient selects a problem they wish to review in detail.  
**Preconditions:**   Patient is logged into the application and selected a problem.  
**Post-conditions:**  Patient is returned the problem's details.  

## Flow  
**Basic Flow:**  

1. Patient indicates they wish to review a problem's details.  
2. Application starts new form where user can view details and records associated to problem.  


**Alternative Flow:**  

3.1 Patient indicates they wish to review a record associated to the problem.  
4.1 Application starts a new form where patient can we view details of the record.  

3.2 Patient indicates they wish to edit problem.  
4.2 Application starts a new form where patient can edit details of the problem.  

3.3 patient indicates they wish to delete the problem.
4.2 Application starts a new form where patient can delete the problem.  

## Exceptions & Qualities & Constraints
**Exceptions:**  None  

**Qualities:**  

* Records associated with the problem should be made available to the user on the form. 

**Constraints:**  

The form should load in a reasonable amount of time.

## Relationships
**Includes:**  View A Record To A Problem, Edit A Patient's Problem, Delete A Patient's Problem  
**Extends:**  
**Related Artifacts:**  
**Notes:**  
**Open Issues:**  
