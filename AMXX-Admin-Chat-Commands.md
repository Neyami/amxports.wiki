

***

**adminchat.as** from adminchat.amxx

Displays hud message
* add adminchat.as to scripts\plugins\AFBaseExpansions\amxports\
* edit scripts\plugins\AFBaseExpansions.as to add the following lines to their respective sections
> #include "AFBaseExpansions/amxports/adminchat"

> AMXAdminChat_Call();
## 

**CHAT COMMANDS**

> @[@|@|@][r|g|b|y|m|c|o]<text> - displays hud message

The number of @ sets the position
* @ = left side of the screen
* @@ = center, mid-top
* @@@ = center, mid-bottom
* r = red
* g = green
* b = blue
* y = yellow
* m = magenta
* c = cyan
* o = orange

example:

@@@othis message will be displayed in the center, mid-bottom in orange

##
**CONSOLE COMMANDS**

> .admin_chat ("message") - sends message to admins

> .admin_psay (target) ("message") - sends private message

> .admin_tsay (color) ("message") - sends left side hud message to all players

> .admin_csay (color) ("message") - sends center hud message to all players