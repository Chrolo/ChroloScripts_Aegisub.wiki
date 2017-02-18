# Chrolo's Library

chrolo/lib.lua is where a lot of useful functions come from. Here I will attempt to explain some of the API and functions available from this file.

note: the whole includes/chrolo/ folder will have to be refactored at some point as it's far too monolithic. I will update this wiki when that happens.
 
***
## Functions available:
| Function name | short description |
|---|---|
| [getTextBound](#getTextBound) | returns the width and height of the given line, as well as sub-component sizes |

***
##getTextBound
### params
* subs : <ASS_File_Data> : The data for the subtitle file. This is needed to exactly style information from.
* line : <ASS_Line> : The line whose boundaries are to be calculated.


