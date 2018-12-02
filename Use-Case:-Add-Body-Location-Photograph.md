# Use Case: Add Body Location Photograph (ID: P7)

## Details  

**Participating Actors:** Patient  
**Goals:** Store photograph of a body location.   
**Triggers:** Patient express's intention to edit body-location's photographs.  
**Preconditions:** Patient is logged in.  
**Post-conditions:** Body-location photos are updated.  

## Flow  
**Basic Flow:**  
1. Patient selects front or back body-location image.  
2. Application switches to camera system, prompts patient to take or upload photograph.  
3. Patient takes the photograph.  
4. Application receives photograph from camera system, displays to patient and prompts Patient to confirm.  
5. Patient confirms image.  
6. Patient may choose to label the image.  
7. Application uploads image to server, and updates the profile of the user.  
**Alternative Flow:**  
 
## Exceptions & Qualities & Constraints
**Exceptions:**  
  3.1 Patient pushes return without taking photograph.  
  3.2 Application aborts new photograph procedure and returns to displaying list of current photographs.  
  
  5.1.1 Patient cancels process with return button.  
  5.1.2 Application discards image and displays list of current photographs.   
  
**Qualities:**  
**Constraints:**  
Phone must have camera usable by application.  

## Relationships
**Includes:**  
**Extends:** Edit Patient Profile, Create Patient Profile  
**Related Artifacts:**  
**Notes:**  
**Open Issues:**  
**Related User Stories:**  
US 11.01.01   
US 11.03.01 
US 08.01.01  
US 11.06.01  