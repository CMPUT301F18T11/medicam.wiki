# Use Case: Edit A Patient's Problem (ID: P4)

## Details  

**Participating Actors:**  Patient  
**Goals:**  Problem's details are updated according to patient's wishes.  
**Triggers:**  Patient indicates they wish to update a selected problem.  
**Preconditions:**  Patient is logged in and has selected a problem.  
**Post-conditions:**  Patient is returned to where they were or the edited problem's details.  

## Flow  
**Basic Flow:**  
1. Patient indicates they wish to edit one of their problems.  
2. Patient is brought to a form to edit the problem.  
3. Patient can review the title of their problem.  
4. Patient can review the date of their problem.  
5. Patient can review the description of their problem.  
6. Patient submits the form to edit their problem.  

**Alternative Flow:** None  

## Exceptions & Qualities & Constraints
**Exceptions:**  

6.1.1 Title is over the character limit  
6.1.2 Application does not proceed.  
6.1.3 Application prompts regarding the character constraint.  
6.1.4 Goto 6  

6.2.1 Description is over the character limit  
6.2.2 Application does not proceed.  
6.2.3 Application prompts regarding the character constraint.  
6.2.4 Goto 6    

**Qualities:**  

* The application should guide the user in data entry. 
* The application should guide the user in date entry with a date related selector.

**Constraints:**  

* The title must be under 30 characters
* The description must be under 300 characters
* Users must be able to create problems offline and sync them later.

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  
**Notes:**  
**Open Issues:**  
