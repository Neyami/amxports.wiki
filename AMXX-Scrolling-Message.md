

***

**scrollmsg.as** from scrollmsg.amxx

Scrolling messages.
* add scrollmsg.as to scripts\plugins\AFBaseExpansions\amxports\
* edit scripts\plugins\AFBaseExpansions.as to add the following lines to their respective sections
> #include "AFBaseExpansions/amxports/scrollmsg"

> AMXScrollmsg_Call();
## 

**COMMANDS**

>.amx_scrollmsg "Message text ###"

(last parameter is a frequency in seconds)


If you want to add the cvar to server cfgs, use the following line
> as_command .amx-scrollmsg "Welcome to §hostname§ -- This server is using AFBase 600"


***
