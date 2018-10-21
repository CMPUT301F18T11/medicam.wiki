# Use Case: Choose Body Location (ID: P8)

## Details  

**Participating Actors:** Patient  
**Goals:** Store a location associated to a body location image for a record.   
**Triggers:** Patient sets body location of a record.  
**Preconditions:** Patient is modifying or creating a record.  
**Post-conditions:** Location is stored and associated to a body location image and record.  

## Flow  
**Basic Flow:**  
1. Patient chooses a body part for a record.  
2. Application asks patient if they wish to specify using a body location image.  
3. Patient confirms.  
4. Application displays list of body location images for the selected body part.  
5. Patient selects one of the images.  
6. Application displays image fully and prompts user to tap a location on the image.  
7. Patient taps image in location they wish to store.  
8. Application displays marker of location detected to be tapped and asks for confirmation.  
9. Patient confirms location.  
10. Application stores location, associating it with the image and record.  
  
**Alternative Flow:**  


## Exceptions & Qualities & Constraints
**Exceptions:**  
3.1 Patient does not confirm.
3.2 Application records the body part but no image is associated for body location.  

5.1 Patient pushes return button.  
5.2 Application records the body part but no image is associated for body location.  

7.1 Patient pushes return button.  
7.2 (goto 4).  

9.1 Patient does not confirm location.  
9.2 (goto 6).  

10.1 Connection to server is offline.  
10.2 Application defers server update until connection is restored.  

**Qualities:**  
**Extends:** Edit Patient Profile 
**Constraints:**  