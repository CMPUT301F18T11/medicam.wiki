# Use Case: Care Provider Create A Record To A Problem (ID: CP1)

## Details  

**Participating Actors:**  Care Provider  
**Goals:**  Care Provider can create a comment record and associate that record to a problem.  
**Triggers:**  Care Provider expresses intention to create a new record.  
**Preconditions:**  Care Provider is logged in and has selected a problem.    
**Post-conditions:**  Care Provider is returned to where they were or the problem's details.  

## Flow  
**Basic Flow:**  
1. Patient indicates they wish to attach a record to a problem.
2. Patient is brought to form to create a record.
7. Patient may add a comment, they are queried for the comment.
8. Patient submits the form to create a record for a problem.


**Alternative Flow:** 

## Exceptions & Qualities & Constraints
**Exceptions:**  

4.2.1 Comment is over the character limit  
4.2.2 Application does not proceed.  
4.2.3 Application prompts regarding the character constraint.  
4.2.4 Goto 8   

**Qualities:**  

* The application should guide the user in data entry. 

**Constraints:**  

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  
**Notes:**  
**Open Issues:**  
