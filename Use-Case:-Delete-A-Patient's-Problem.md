# Use Case: Delete A Patient's Problem (ID: P3)

## Details  

**Participating Actors:**  Patient  
**Goals:**  Patient deletes a problem they no longer wish to record.  
**Triggers:**  Patient indicates they wish to delete a selected problem  
**Preconditions:**  Patient is logged in and has selected a problem.  
**Post-conditions:**  Problem is deleted as per Patient's request.  

## Flow  
**Basic Flow:**  
1. Patient selects a problem to they wish to delete
2. Application navigates to problem deletion form.  
3. Patient confirms they wish to delete the problem.  
4. Patient submits the form to delete their problem.  
5. Application navigates to list of patient's problems.  

**Alternative Flow:** None  

3.1.1 Patient decides not to decide problem.
3.1.2 Application navigates to list of patient's problems.  


## Exceptions & Qualities & Constraints
**Exceptions:**  

**Qualities:**  

* Patient should be prompted that this action has irreversible effects.

**Constraints:**  

* Patient must confirm their intent.  

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  Edit a Patient's Problem 
**Notes:**  
**Open Issues:**  
**Related User Stories:**  
US 01.04.01  
US 08.01.01  
