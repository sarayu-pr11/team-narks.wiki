# INITIAL PLANNING
***


**Summary:** For my create task, I am creating a typing game like the nitro type that tests users' ability to type accurately, efficiently, and quickly. There will be a list of phrases that the user will have to type through. If users type in a reasonable amount of time and with accuracy, they are awarded a score/percentage. They can progress through a few levels. This game is essentially made to test the user's typing skills.

## Requirements:
***

□ Instructions for input:
* Users click the button to start the game
* Users type into the text box, which prompts the code to check with every character typed if it matches with the sentence. 
***

□  Use of at least one list (or another collection type):
* Use a random quote/phrase/sentence API to generate random phrases that users can type out
* Convert string from the quote into an array where each individual character is an element in the array (that way when the user types the characters in, it can cross-check it against the array)

***
□ At Least 1 Procedure:
* Procedure name: displayScore
* Return type: integer
* Parameters: 
* * var=crossCheck (the crossCheck variable will be a boolean value that returns true or false after the quote character array (its own element) is cross-checked with what the user types in. Obviously, the crossCheck variable = true if the user typed in every character correctly).
* * timeTaken is another variable which tracks how much time the user spent on typing a quote out
* Function will essentially display a score to the user based on the crossCheck parameter (which checks accuracy) and timeTaken variable (which checks speed)
* perhaps can also take timetaken + charactersMissed (another variable tracking how many characters you type incorrectly). This will be the displayed score, and the lower the score, the better.
**Maybe another procedure that turns each character green if you type it correctly, and red once you make a mistake. Essentially you are typing in the quote in a text box, but the characters change color as you type it depending if it matches correctly**

***
□  Algorithm that includes sequencing, selection, and iteration:
* Iteration is accomplished as the code continuously checks what the user is typing against the given quote
* Sequencing: Only after the code is checked, will the algorithm call the displayScore feature
* Selection:

* Calls to your student-developed procedure: Can call to any of the two I listed above during the algorithm
* Instructions for output: Can maybe play victory music, error sound when there is an error, congrats page, (the green?red character typing I've listed above could also be visual output)

***
# FIRST RUNTHROUGH IMPLIMENTATIONS
* User Input: User types in sentence
* List: Hardcoded randomized list
* Multiple procedures (most of my code was in procedures)
* Sequencing: Procedures called in order at the end
* Iteration was done in the while loop
* Selection was done through the error count word list
* Output was the score that was printed 

### Still need to add:
* Time Taken variable
* Clean up terminal/run it on something with better design features?
* Red colored text as you type -- not able to backspace?
***

***
# FIRST DRAFT SUBMISSION:
* Video:
* Code:
* Written Prompts: