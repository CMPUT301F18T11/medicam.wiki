# Use Case: Add Body Location Photograph (ID: P10)

## Details  

**Participating Actors:** Patient  
**Goals:** Store photograph of a body location  
**Triggers:** Patient pushes button for editing body-location's photographs  
**Preconditions:** Application is in profile screen.    
**Post-conditions:** Photograph is associated with appropriate body-location type and uploaded to server    

## Flow  
**Basic Flow:**  
1. Patient selects front or back body-location image.  
2. Application switches to camera system, prompts patient to take or upload photograph.  
3. Patient takes the photograph.  
4. Application receives photograph from camera system, displays to patient and prompts Patient to confirm.  
5. Patient confirms image.  
6. Application uploads image to server, and updates the profile of the user.  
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
**Extends:**  
**Related Artifacts:**  
**Notes:**  
**Open Issues:**  