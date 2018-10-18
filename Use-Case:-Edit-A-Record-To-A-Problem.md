# Use Case: Edit A Record To A Problem (ID: C2)

## Details  

**Participating Actors:**  Patient, Care Provider  
**Goals:**  User can edit details of a given record.  
**Triggers:**  User expresses intention to edit a selected record.  
**Preconditions:**  User is logged in and has selected a record and has edit permissions.  
**Post-conditions:**  User returned the details of the edited record.    

## Flow  
**Basic Flow:**  
1. User selects a record to edit.  
2. User is brought to a form to edit the problem.  
3. Patient may add/edit a title.
4. Patient may add/edit a photos, they are queried the photo’s location or to take a photo.
5. Patient may add/edit a geo-location, they are queried for the location.
6. Patient may add/edit a body-location, they are queried for the location.
7. Patient may add/edit a comment, they are queried for the comment.
8. Patient submits the form to edit a record for a problem.


**Alternative Flow:** 

* Patient may clear attachments to records after 4. if one is present.

## Exceptions & Qualities & Constraints
**Exceptions:**  
8.1.1 Photo a is over the file size.  
8.1.2 Application does not proceed.  
8.1.3 Application prompts regarding the constraint.  
8.1.4 Goto 8

8.2.1 Description is over the character limit  
8.2.2 Application does not proceed.  
8.2.3 Application prompts regarding the character constraint.  
8.2.4 Goto 8   

**Qualities:** 
* The application should guide the user in data entry. 
  
**Constraints:**  
* Photos have a file size limit.  
* Records can only contain 10 photo attachments.  


## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  
**Notes:**  
**Open Issues:**  
