# Details of the JavaScript data file

The Choices JavaScript library expects the data to be set up in a specific way.



## Variables

Any variables used in the game must be set up so the program knows how to handle them. You need an array of variables, each defined by a dictionary. Variables are limited to integers, strings and Booleans (flags).

```
const variables = [
  {name:'_story_title', value:'Choices Test'},
  {name:'_starting_passage', value:'start'},
  {name:'_current_passage', value:''},
  {name:'_money_format', value:'!$1.2!($1.2)!'},
  {name:'ammo', value:7},
  {name:'cash', value:423, money:true},
  {name:'hat colour', value:2, list:['red', 'blue', 'yellow'},
]
```

The first four here are used by the game; the first three must be present (but _current_passage will get set so can be left blank). The fourth must be present if you have any variable set to be money.

Each variable has these attributes:

**name** (string)

**value** (string, integer or Boolean)

**description** (optional)

**list** (array of strings; optional, for integer or Boolean only) If present, the relevant member of the list will be displayed, rather than the number or Boolean. For example, if the value is two, then the third member of the list will be displayed - we start from zero. If the value is outside the range the number will be shown instead. For Booleans, the first string will be used for false and the second for true.

**money** (Boolean; optional, for integer only) If present and set to true, the number will be displayed as money, using __money_format_

String Variables cannot contain new line characters or quote marks. Variable names that start with an underscore are system variables - that is to say, do not change them yourself and avoid naming your own like that.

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

**name** (string) The name of the passage to link to.

**text** (string, optional) The text to display, if absent the name will be used instead

**script** (string, option) Script to run if clicked

**and** (string, option) A set of conditions, all of which must be true for this choice to be displayed. If this is absent it is effectively "true".

**or** (string, option) A set of conditions, any one or more must be true for this choice to be displayed. If this is absent it is effectively "true".
  

### Conditionals

You can use a Boolean as a condition on it own. A number on its own will be considered false if zero and true otherwise. A string will be considered zero if empty.

You can use a percentage sign followed by a number to give some randomness. %25 will be true 1 time out of four.

### Comparisons

You can do comparisons inside "if" directives and in the conditions of links. Multiple conditions should be separated by spaces.

They are case-sensitive. Literal values must be on the right, and you cannot include spaces in literal text.

You can use < and > to test for substrings; (str < substring) and (str < str) are both true. Note that a < a is true for a string, and false for a number


### Assignments

Assignments set or change the value of variables, and can be done inside "if" or "set" directives or the script of a link.

Multiple assignments should be separated by semi-colons. 

```
<<set a=-9>>
<<set b="a string"; c=14>>
```

You can assign a random number. The random function will give a number from zero to one less than the given number; die will give a number from 1 to the given number.

```
<<set a=random(4); b=die(6)>>
```

### Conditional Assignments

You can make an assignment conditional with an _all_ or _any_ command. An if command goes inside a "set" directive.

```
<<set any (a=4) b=-3; c+=3>>
```

The _all_ or _any_ must be at the start of the "set" directive, and it will apply to all the subsequent assignments in that directive. In the example, if a is four, then both b and c will get changed, otherwise neither of them do. If you want c to be changed regardless, put it in its own "set" directive.

The condition can have multiple requires; use _all_ to require that all must be true or _any_ if at least one must be true (if you only have one condition, you can use either; it makes no difference).

You can add an else too (but no if else or nesting or whatever).

```
<<set any (a=4) b=-3; c+=3 else b=14>>
```

## Display value

Use a dollar sign followed by the name of a variable to show its value.

Note that assignments are done _before_ showing values. If you display a variable at the start of the passage, and assign it a value at the end, it will show the newly assigned value.

## Log

The log directive will print a message in the browser console. You can use $ to insert variable values (this is the value at that moment in the page, rather than after processing). This can be used for debugging.

# Notes

Currently if statements cannot be nested
