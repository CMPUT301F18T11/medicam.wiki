# Use Case: Patient Creates A Record To A Problem (ID: P4)

## Details  

**Participating Actors:**  Patient  
**Goals:**  Patient can create a record and associate that record to a problem.  
**Triggers:**  Patient expresses intention to create a new record.  
**Preconditions:**  Patient is logged in and has selected a problem.    
**Post-conditions:**  A new record is created as per Patient's request, record is associated with problem.
## Flow  
**Basic Flow:**  
1. Patient indicates they wish to attach a record to a problem.
2. Application navigates to form to create a new record.  
3. Patient may add a title.
4. Patient may add a photos, they are queried the photo’s location or to take a photo.
5. Patient may add a geo-location, they are queried for the location.
6. Patient may add a body-location photo reference, they are queried for the location.
7. Patient may add a comment, they are queried for the comment.
8. Patient submits the form to create a record for a problem.
9. Application navigates to form to view the created record.  

**Alternative Flow:** 

4.1.1 Patient may clear attachments to records after 4. if one is present.


## Exceptions & Qualities & Constraints
**Exceptions:**  

8.1.1 Photo a is over the file size.
8.1.2 Application does not proceed.  
8.1.3 Application prompts regarding the constraint.  
8.1.5 Goto 8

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
**Extends:**  Create A Record To A Problem  
**Related Artifacts:**  View List of Records  
**Notes:**  
**Open Issues:**  
** Related User Stories **  
US 01.05.01   
US 09.01.01   
US 09.01.02   
US 09.03.01  
US 10.01.01  
US 08.01.01  
US 11.05.01 