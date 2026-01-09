This is an alternative to Twine... and any number of other systems. So why create it, what does it do _different_?

My motivation was to make large, complicated games easier to create. More specifically, that means dividing the game into chapters, and have each chapter reasonably self-contained and easy to find, and to make code easier to track. It is more about how passages are organised to help authors than anything else.

In Twine a passage has a title and tags, but everything else - all code, all the story and all the player choices - go in one big text box. Part of the reason for that is its versatility - it can support different coding formats and it can support links within the text as well as links at the end. 

This system does not offer that versatility. There is only one coding format, the built-in one. And options must be listed after the text. However, that means the choices can be split out from the passage, and once you do that you can then give choices new options that are separate to the text. Click the "Advanced" checkbox for a choice, and now you can have an option only appear when certain conditions are met, and run a script when it is chosen. You can do that in Twine, but it gets very messy.

Similarly you can have a script run when the plater arrives at a passage, and the code for that is separate to the text. You can still put code within the text, but that code only affects what is displayed. That is a limitation, but I think it is good to separate the bit that handles the text the player sees and the bit that changes the game state.

You can flag a passage as a portal, which means the script is run, but then the player is taken straight to the first visible choice, without seeing the passage. You could use this at the start of a chapter, having several possible routes to get here, and in the the portal passage you check game state is what you are expecting, then quietly send the player to the appropriate start for the chapter, depending on what she did previously.

In Choices you have to declare variables. Any changing game state is done via variables, which are limited to strings, integers and Booleans (flags). The reason for having them declared is that the software can then check against that list in your scipts, and spot typos before the game is run. Plus, you can add a comment to a variable when you declare it, so when you come back to your game after three months you know what it is.

Integers can be lists, i.e., set to string in a set list. When displayed, they will be shown as the relevant string, rather than the number. Integers can also be tagged as money, and will get displayed in a consistent format set by the author.