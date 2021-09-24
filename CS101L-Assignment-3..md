Elijah Stroot

The Great and Powerful Flarsheim. You’ll need to use many types of loops for this assignment.  Some may be nested in others, for instance you may have an outer loop in a game that keeps playing, and an inner loop performing another iterative task.  You’ll want to think and experiment with the best ways to implement.  In this lab, the great prognosticator “Flarsheim”, will let the user choose a number in their head from 1 to 100.  It will then ask the remainder of this number when divided by 3, 5 and 7.  Your program must validate proper input on each.  The remainder when divided by 3 can only be 0, 1 or 2.  The remainders for 5 and 7 are different.  To find what number the user is thinking of just find the number from 1 to 100 that has the same remainder for 3, 5, and 7 and astound them withthe result.They are then asked if they want to play again.  The player may enter Y or N only.You can work on this bottom up or top down.  Bottom up means working on individual low level details first.  For instance, possibly write the code to get input for the remainder of 3.  Remember it has to validate that, so the loop should continue to run while the user gives bad input.  Top down means you work on the overall flow first without any details filled in.  Possibly create the outer loop to continue playing, then with successive iterations keep applying more detail.

#url to link screenshots
#explain code and output
#url to link code

https://github.com/elijahstroot/CS101L/tree/main/Assignment_3/Screenshots
Code:
# 1. We need to establish variables for the remainders and the user input. 
# 2. We need to make a loop that continues to run until the user does not want to play anymore. 
# 3. We need to create conditions that say the remainders must be within a certain range. 
# 4. As long as those conditions are met, then the remainders will be used to determine "i", which will be the original number.
# 5. Tell them the original number that they had in their head.  
# 6. We need to create another condition that if the original number is not between 0 - 100, then they need to try a different number. 
# 7. Ask if the user wants to play again. 
# 8. If not, then have a parting phrase. 

Output is simple. As long as we get remainders that the program can use, the program will tell the user what their original number was. If the remainders seem to be from a number that is bigger then 100, the program will tell the user that they need to pick another number between 1 and 100. 

https://github.com/elijahstroot/CS101L/tree/main/Assignment_3/Code



