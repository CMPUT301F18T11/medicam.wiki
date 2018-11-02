# Use Case: Choose Body Location (ID: P8)

## Details  

**Participating Actors:** Patient  
**Goals:** Store a location associated to a body location image for a record.   
**Triggers:** Patient sets body location of a record.  
**Preconditions:** Patient is modifying or creating a record.  
**Post-conditions:** Location is stored and associated to a body location image and record.  

## Flow  
**Basic Flow:**  
1. Patient selects body-location option.    
2. Application prompts for front or back body-location image.    
3. Patient selects either option.    
4. Application displays image for selected option, prompting for user to tap location.    
5. Patient taps somewhere on the image.    
6. Application displays a marker in tapped position and asks patient to confirm.  
7. Patient confirms.  
8. Application associates position and body-location image to record.    
  
**Alternative Flow:**  


## Exceptions & Qualities & Constraints
**Exceptions:**  
3.1 Patient pushes return button.  
3.2 Application returns to edit/create record screen.    

5.1 Patient pushes return button.  
5.2 (goto 2).  

7.1 Patient does not confirm.    
7.2 (goto 4).  

8.1 Connection to server is offline.  
8.2 Application defers server update until connection is restored.  

**Qualities:**  
**Extends:** Edit Record, Create Record   
**Constraints:**  
**Related User Stories: **  
US 11.02.01  