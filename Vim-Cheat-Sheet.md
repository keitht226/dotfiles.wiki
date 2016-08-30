# Movement
| Description | Vim Command |
| --- | --- |
| up,down,left,right | kjhl |
| jump to the beginning of the next word | w |
| jump to the beginning of the previous word | b |
| jump to the next occurrence of _char_ | f _char_ |
| jump to the previous occurrence of _char_ | F _char_ |
| page up | ctrl u |
| page down | ctrl d |
| jump to end of line | $ |
| jump to beginning of line | 0 |
| jump to line _line nu_ | : _line nu_ or gg _line number_ | 
| jump to begging of file | gg | 
| jump to end of file | G |
| jump to declaration of function/variable within current file | gd |
| return to original position from any jump | ctrl o |

#Find/Replace
| Description | Vim Command |
| --- | --- |
| Search forward for _string_ | /_string_ |
| Search backwards for _string_ | ?_string_ |
| jump to next result | n |
| jump to previous result | N |
| Find and Replace all of _stringA_ with _stringB_ | :%s/_stringA_/_stringB_/gc |
| Remove highlight after search | :nohl |
| Find all occurrences of word under cursor | * |

#Editing
| Description | Vim Command |
| --- | --- |
| split window horizontally | :split |
| split window vertically | :vsplit or :vs |
