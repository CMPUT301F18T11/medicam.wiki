# Use Case: Edit A Patient's Problem (ID: P2)

## Details  

**Participating Actors:**  Patient  
**Goals:**  Problem's details are updated according to patient's wishes.  
**Triggers:**  Patient indicates they wish to update a selected problem.  
**Preconditions:**  Patient is logged in and has selected a problem.  
**Post-conditions:**  Problem's details are modified as per Patient's request.

## Flow  
**Basic Flow:**  
1. Patient indicates they wish to edit one of their problems.  
2. Application navigates to form where patient can edit the selected problem.  
3. Patient can review the title of their problem.  
4. Patient can review the date of their problem.  
5. Patient can review the description of their problem.  
6. Patient submits the form to edit their problem.  
7. Application navigates to form where patient can view the updated selected problem.  

**Alternative Flow:** None  

3.1.1 Patient indicates they do not wish to edit their selected problem.
3.1.2 Application returns the the form they were present beforehand.

3.2.1 Patient indicates they wish to delete the selected problem.
3.2.2 Application navigates to the deletion form.  


## Exceptions & Qualities & Constraints
**Exceptions:**  

6.1.1 Title is over the character limit  
6.1.2 Application does not proceed.  
6.1.3 Application prompts regarding the character constraint.  
6.1.4 Patient enters a new title.  
6.1.5 Goto 6  

6.2.1 Description is over the character limit  
6.2.2 Application does not proceed.  
6.2.3 Application prompts regarding the character constraint.  
6.1.4 Patient enters a new title.  
6.1.5 Goto 6  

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
**Related Artifacts:**  View A Problem, Delete A Patient's Problem  
**Notes:**  
**Open Issues:**  
**Related User Stories:**  
US 01.01.02  
US 01.01.03  
US 01.03.01  
US 08.01.01  
