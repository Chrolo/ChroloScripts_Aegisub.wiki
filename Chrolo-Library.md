# Chrolo's Library

chrolo/lib.lua is where a lot of useful functions come from. Here I will attempt to explain some of the API and functions available from this file.

note: the whole includes/chrolo/ folder will have to be refactored at some point as it's far too monolithic. I will update this wiki when that happens.
 
***
## Functions available:
| Function name | short description |
|---|---|
| [getTextBound](#gettextbound) | returns the width and height of the given line, as well as sub-component sizes |
| [getTextBoundCoords](#gettextboundcoords) | returns the coordinates for the 4 corners of the line |


***

##getTextBound
### params
* __subs__ : `<ASS_File_Data>` : The data for the subtitle file. This is needed to exactly style information from.
* __line__ : `<ASS_Line>` : The line whose boundaries are to be calculated.

### returns
This function returns 3 parameters:

1. width of text bounds
* height of text bounds
* an array containing more detailed information on the sign:
  * Each new line encountered is split into a seperate object
  * `height`: height of that line
  * `width`: width of that line
  * for each line, it is also split up by the tags present, with sizes of each tag section being calculated.

***

##getTextBoundCoords

This function is mainly useful for messing around with your \an without changing the text's position.

### params
* __subs__ : `<ASS_File_Data>` : The data for the subtitle file. This is needed to exactly style information from.
* __line__ : `<ASS_Line>` : The line whose corner co-ordinates are to be calculated.

### returns
This function returns a single parameter:
* An array of co ordinates:
  * `[1]` ~= top left corner
  * `[2]` ~= top rightcorner
  * `[3]` ~= bottom right corner
  * `[4]` ~= bottom left corner
    * `[<x>, <y>]`