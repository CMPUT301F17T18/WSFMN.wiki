# Use Cases
## Habits
1.1. [AddNewHabit - US 01.01.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/AddNewHabit)  
1.2. [ - US 01.02.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
1.3. [ - US 01.03.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
1.4. [ - US 01.04.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
1.5. [ - US 01.05.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
1.6. [ - US 01.06.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
1.7. [ViewTodaysHabits - US 01.07.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/ViewTodaysHabits)  
1.8. [ViewHabitTypeStats - US 01.08.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/ViewHabitTypeStats)  

## Habit Events
2.1. [ - US 02.01.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
2.2. [ - US 02.02.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
2.3. [ - US 02.03.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
2.4. [ - US 02.04.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
2.5. [ - US 02.05.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
2.6. [ - US 02.06.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
2.7. [ - US 02.07.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  

## Profile
3.1. [UserProfile - US 03.01.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/UserProfile)  

## Habit History
4.1. [ViewHabitHistory - US 04.01.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/ViewHabitHistory)  
4.2. [FilterHabitHistoryByType - US 04.02.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/FilterHabitHistoryByType)  
4.3. [FilterHabitHistoryByCommentString - US 04.03.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/FilterHabitHistoryByCommentString)  

## Habit Following and Sharing
5.1. [ - US 05.01.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
5.2. [ - US 05.02.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
5.3. [ - US 05.03.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  

## Geolocation and Maps
6.1. [ - US 06.01.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
6.2. [ - US 06.02.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
6.3. [ - US 06.03.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  
6.4. [ - US 06.04.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)  

## Offline Behaviour
7.1. [ - US 07.01.01](https://github.com/CMPUT301F17T18/WSFMN/wiki/)

***


## Name: **AddNewHabit**  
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