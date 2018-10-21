# Glossary

### Body Location Pictures

A body location picture(s) are front and back body-location pictures that the patient takes. These pictures are used so that the patient can indicate where photo records are taken on the patient's body. Body location pictures are the paper-doll-cut-out that the patient can click to select a body part. Body location photos can be of a the whole body or a specific body part. 

A patient can:
1. Upload at least front and back body-locations pictures
2. Click a point on a body-location picture to indicate where problem is
3. Have at least 2 body location pictures 


### **Problem**

A problem is a case that a user creates with the intent to keep track of any medical issues that the user may have. A problem is denoted with a title (min 30 chars), date started, and a brief description (max 300 chars). A user may have more than 1 problem at a time. 

A patient can:
1. View a list of problems with their titles, dates, and numbers of records
2. Edit the details for any one of a problems
3. Able to delete any problem
4. Add records to problem


A care provider can:

1. Able to browse their patient's problems.


### Record

A record is a list that a user may attach to a problem. A record may contain photos, locations, and comments. A record belongs can belong to more than 1 problem (Don't know if this is correct) and there may be more than 1 record per problem. Each record contains a timestamp.

A patient can:
1.  View all of the records of a given problem, including its title, description, photos, etc.
2. Add records to problems
3. Add a geo-location to a record
4. Add a body location to a record
5. Add a title and comment to a record
6. Add one or more photos (MAX 65535 bytes per photo)
7. Search for records that contain all the keywords

A care provider can:
1. Add a comment record to a patient's problems
2. View all records of a given a given problem from a patient

### User
A user is a user that log-in's with their unique userid. Each user must have a user profile. There are two different types of users:
* Patient - A patient is a user that wants to keep track of medical issues
* Care provider - A care provider is a user that is able to view their patient's problems and add patients they are assigned to. 

### User Profile
Each user has a user profile. A user profile contains a unique userid (MIN 8 chars) and contact information. Contact information includes an email address and a phone number

A patient and care provider can:
1. Edit the contact information of their profile
2. Able to retrieve contact information when a username is shown


### Copyright
Copyright License goes here
