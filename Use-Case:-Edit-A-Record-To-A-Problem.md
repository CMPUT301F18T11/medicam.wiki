# Use Case: Edit A Record To A Problem (ID: C5)

## Details  

**Participating Actors:**  Patient, Care Provider  
**Goals:**  User can edit details of a given record.  
**Triggers:**  User expresses intention to edit a selected record.  
**Preconditions:**  User is logged in and has selected a record and has edit permissions.  
**Post-conditions:**  Record of problem edited as per User's request.  

## Flow  
**Basic Flow:**  
1. User selects a record to edit.  
2. Application navigates to form to edit record.
3. User may add/edit a title.  
4. User may add/edit a photos, they are queried the photo’s location or to take a photo.
5. User may add/edit a geo-location, they are queried for the location.
6. User may add/edit a body-location, they are queried for the location.
7. User may add/edit a comment, they are queried for the comment.
8. User submits the form to edit a record for a problem.
9. Application navigates to view edited record.  

**Alternative Flow:** 

* Patient may clear attachments to records after 4. if one is present.

3.1.1 User indicates they wish to delete the record.  
3.2.1 Application navigates to form where user can confirm their intention.  

3.2.1 User indicates they no longer wish to edit the record.  
3.2.2 Application navigates back to previous form.  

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
**Related Artifacts:**  View A Record To A Problem,  Delete A Record To A Problem  
**Notes:**  
**Open Issues:**  
**Related User Stories:**  
US 02.02.01  
US 02.03.01  
US 02.04.01  
US 02.05.01  
US 02.06.01  
US 02.07.01  
US 02.08.01  
US 02.09.01  
US 09.01.01  
US 09.01.02  
US 10.02.01  
US 08.01.01  