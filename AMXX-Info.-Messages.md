

***

**imessage.as** from imessage.amxx

Center typed colored messages.
* add imessage.as to scripts\plugins\AFBaseExpansions\amxports\
* add imessage.txt  to scripts\plugins\AFBaseExpansions\amxports\configs\
* edit scripts\plugins\AFBaseExpansions.as to add the following lines to their respective sections
> #include "AFBaseExpansions/amxports/imessage"

> AMXInfomsgs_Call();
## 
* edit imessage.txt to add permanent messages
# 
**COMMANDS**

>.amx_imessage "message text RRRGGGBBB"

(last parameter is a color in RRRGGGBBB format)
to add temporary messages (stays until server restarts/as_reloadplugins)
#
>.amx_freq_imessage 180

frequency in seconds of colored messages

If you want to add the cvar to server cfgs, use the following line
> as_command .amx-freq-imessage 180


***
