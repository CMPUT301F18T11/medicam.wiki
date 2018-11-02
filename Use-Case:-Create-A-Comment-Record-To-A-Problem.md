# Use Case: Create A Comment Record To A Problem (ID: CP3)

## Details  

**Participating Actors:**  Care Provider  
**Goals:**  Care Provider can create a comment record and associate that record to a problem.  
**Triggers:**  Care Provider expresses intention to create a new record.  
**Preconditions:**  Care Provider is logged in and has selected a problem.    
**Post-conditions:**  Care Provider creates a comment record on the selected problem.  

## Flow  
**Basic Flow:**  
1. Care Provider indicates they wish to attach a record to a problem.
2. Application prompts Care Provider with a form to create the record.  
3. Care Provider submits filled form.  
4. Application navigates to new form where Care Provider can view the problem's records.

**Alternative Flow:** 

## Exceptions & Qualities & Constraints
**Exceptions:**  

4.2.1 Comment is over the character limit  
4.2.2 Application does not proceed.  
4.2.3 Application prompts regarding the character constraint.  
4.2.4 Goto 8   

**Qualities:**  

* The application should guide the user in data entry. 

**Constraints:** Care Provider may only create records with a title and a comment.    

## Relationships
**Includes:**  
**Extends:**  Create A Record To A Problem  
**Related Artifacts:**  View A Record To A Problem  
**Notes:**  
**Open Issues:**  
**Related User Stories:**  
US 08.01.01  
US 07.03.01  
US 02.07.01  