# Use Case: Add Body Location Photograph (ID: P10)

## Details  

**Participating Actors:** Patient  
**Goals:** Store photograph of a body location  
**Triggers:** Patient pushes button for editing body part's photographs  
**Preconditions:** Application is in body location settings screen   
**Post-conditions:** Photograph is associated with appropriate body part and uploaded to server    

## Flow  
**Basic Flow:**  
1. Patient selects body part.  
2. Application lists current photographs associated with body part.  
3. Patient selects "Add Photograph" button.  
4. Application switches to camera system, prompts patient to take photograph.  
5. Patient takes the photograph.  
6. Application receives photograph from camera system, displays to patient and prompts Patient for an image title.  
7. Patient submits image title of photograph.  
8. Application stores image and title to server, and updates the list of photographs displayed to the user.
**Alternative Flow:**  
 
## Exceptions & Qualities & Constraints
**Exceptions:**  
  5.1 Patient pushes return without taking photograph.  
  5.2 Application aborts new photograph procedure and returns to displaying list of current photographs.  
  
  7.1.1 Patient cancels process with return button.  
  7.1.2 Application discards image and displays list of current photographs.  
  7.2.1 Patient provides no title or provides a title already in use.  
  7.2.2 Application displays error message, prompts for appropriate title (redo 7).   
  
  8.1 No internet connection.  
  8.2 Application defers update until connection is restored. 
  
**Qualities:**  
**Constraints:**  
Phone must have camera usable by application.  

## Relationships
**Includes:**  
**Extends:**  
**Related Artifacts:**  
**Notes:**  
**Open Issues:**  