Name: **AddNewHabit**  
Actors: Habit Planner (primary)  
Goal: Add new habit to Habit Tracker  
Trigger: Habit Planner chooses the AddNewHabit option  
Precondition: Habit Planner knows the type, title, reason and date of the habit  
Postcondition: On success, a new habit is added to Habit Tracker  


Basic Flow:  
Habit Planner chooses AddNewHabit


System prompts Habit Planner to enter the habit details (precondition values)  
System checks uniqueness of habit title  
System stores the new habit  
Go to the habit day planner // Edited by Fredric (was Goto the habit list)

Exceptions:
Habit Planner does not enter a title
2.1     System displays an error  
2.2	System returns to step 2  
2.3	If type of habit is not given, use default value ‘Other’ and proceed  
2.4	If date is not specified or date is before today, use today’s date and proceed  
3.	If title is not unique alert user  
3.1	System returns to step 2  
4.	If habit is not successfully stored, alert user to “Try again later”  

Qualities:  
Constraints:  
Includes:  
Extends:  
Related:  
Artifacts:  
Notes: User creates a new habit and when they give a type we want it to autocomplete or add the new type that they’ve entered.  
Open:  
Issues:  

**AddNewHabit**  
**User Intention (Habit Planner)**	_System Responsibility_  
**User initiates adding new habit**  
_Request the details of the new habit_  
**User will supply the habit details**  
_Check constrains on the details and store the new habit_ 
