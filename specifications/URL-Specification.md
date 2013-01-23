Status: **testing**  
Working Draft for Version 1.1, "[[Barn Owl|Barn]]," URL format

### Revision History

* Version 1.1 (**Current**): Removed parameters specific to [[injectable applications]].  
* Version 1.0: First draft.

### Domains:

Privly will support any domain, but initially we will have a short default [[whitelist|Whitelist]] for automatic injection. The whitelist combined with the user preferences will set the link's [mode of operation](link-operation-modes).

### Parameters
The URL format for [[Barn]] places parameter strings in the URL anchor as well as the server parameters. Parameters in the anchor text are never sent to the remote server, whereas server parameters are. In cases where the parameter is specified as both a server parameter and an anchor parameter, the anchor parameter is ignored.

_Anchor or Server Parameters:_
* privlyInject1 (Required): Indicates the link is capable of being injected according to the [[Barn]] specification.
* privlyBurntAfter: specifies a time in seconds in the Unix epoch until the content is likely destroyed on the remote server. Destruction of the content should result in a change of message, but not a request to the remote server for the content
* privlyBurntMessage: Display this message if the content was burnt, as ndicated by the burnAfter parameter.
* privlyPassiveMessage: Display this message when the extension is in passive mode.
* privlyPassive: Forces the link into passive mode 
* privlyExclude: Force the link to not be replaced or put into passive mode

