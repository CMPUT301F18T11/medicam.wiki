# Use Case: Create A New Problem (ID: P1)

## Details  

**Participating Actors:** Patient  
**Goals:**  A new problem is created and associated to the patient.  
**Triggers:**  The patient indicates they wish to create a new problem.  
**Preconditions:**   Patient is logged into the application.  
**Post-conditions:**  New Problem is created and associated with Patient.

## Flow  
**Basic Flow:**  

1. Patient indicates they wish to create a new problem
2. Application navigates to a problem creation form.
3. Patient notes a title for the problem
4. Patient notes a date started for the problem
5. Patient notes a brief description for the problem.
6. Patient submits the form to create a new problem.
7. Application navigates to the newly created problem.

**Alternative Flow:**  

* None


## Exceptions & Qualities & Constraints
**Exceptions:**  

6.1.1 Title is over the character limit  
6.1.2 Application does not proceed.  
6.1.3 Application prompts regarding the character constraint.  
6.1.4 Patient edits form.  
6.1.5 Goto 6  

6.2.1 Description is over the character limit  
6.2.2 Application does not proceed.  
6.2.3 Application prompts regarding the character constraint.  
6.2.4 Patient edits form.  
6.2.5 Goto 6  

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
**Related Artifacts:**  View List of Problems  
**Notes:**  
**Open Issues:**  
**Related User Stories:**  
US 01.01.01  
US 01.01.02  
US 01.01.03  
US 08.01.01  
