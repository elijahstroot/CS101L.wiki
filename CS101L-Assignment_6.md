CS101L Elijah Stroot Assignment_6

The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken.  http://en.wikipedia.org/wiki/Caesar_cipherWe need you to write a utility that Encodes and Decodes a Cipher.  

Screenshots
https://github.com/elijahstroot/CS101L/tree/main/Assignment_6/Screenshots

SourceCode:
https://github.com/elijahstroot/CS101L/tree/main/Assignment_6/Code

Steps for Code:
1. creating a loop that continues to run until the user quits
2. we are going to print a menu for them to view and then present three options for them to choose from
3. If their option is 1, then we will take a string and encode it
4. We will encode this within a created function by taking the string, making it into a list, going through the list using a loop, and changing the characters.  
5. Once the characters are changed, we will add this to a new list, and then change that list back into a string. 
6. If the user's option is 2, then we will take a string and decode it using the same process given above. 
7. If the user's option is 3 or Q, then we will ultimately stop the program and tell them to have a great day. 

Output is simple. 
We are given a menu, we are told to pick an option for what section of the menu we want to take use of. For example, if we picked option 1, it will tell us to input a string to be encoded and then it will encode it for us. Once it is done encoding it for us, it will then print the menu again. It will continue to do these steps until we pick option 3, "Q", at which point the program will tell us to have a nice day. 



