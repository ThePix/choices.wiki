# Details of the JavaScript data file

The Choices JavaScript library expects the data to be set up in a specific way.

## Globals

```
title
starting_passage
money_format
```

These are all strings. The first is the name of your game, the second the name of the passage to start at, the third specifes how money is to be displayed, and is not required if you do not use the money variable type.

## Passages

Passages are defined in an array of dictionaries, one dictionary per passage. Each passage can have a number of attributes.

**name** (string) A name the system can identify the passage by. It must be id-unique. That means they must be unique when characters other than letters, digits and underscores are stripped out.

**title** (string, optional) A title to display above the passage text. If absent, no tile is displayed.

**class** (string, optional) The CSS class to use for this passage, defaults to "default" if not specified. This allows you to change colours, fonts, etc. for groups of passages. you can also use this to group passages for other purposes.

**text** (string) This is the passage itself, the text the player sees. Directives can be embedded to control what is displayed and to charge global variables.

**portal** (Boolean) If true, go straight to the first visible choice, without showing any text and without waiting for player input. Any commands embedded in the passage text and the selected link will be run however. You can control which link would be visible as normal, and hence which is used. 

**link_list** An array of links. If absence or empty, the game stops here.

## Links
  
Each link has:
  name or the passage to link to
  text (optional)
  script to run if clicked (optional)
  and script to run to check if visible (optional)
  or script to run to check if visible (optional)
  
  
An array of variables
Each variable has:
  name
  type (int, flag or string only)
  description (optional)
  value




Comparisons
Case-sensitive
Literal values must be on the right
Cannot include spaces in literal text
Use < and > to test for substrings; (str < substring) and (str < str) are both true
Note that a < a is true for a string, and false for a number


Statements
Separated by semi-colons
a=-9
b="a string"
if (a=4) b=-3
if (f) c+=3
Do not put set commands inside if commands

Currently if statements cannot be nested

Portal