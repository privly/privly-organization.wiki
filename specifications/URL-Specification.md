Status: **testing**  
Working Draft for Version 1, "[[Barn Owl|Barn]]," URL format

### Domains:

Privly will support any domain, but initially we will have a short default [[whitelist|Whitelist]] for automatic injection. The whitelist combined with the user preferences will set the link's [mode of operation](link-operation-modes).

### Parameters
The URL format for [[Barn]] places parameter strings in the URL anchor as well as the server parameters. Parameters in the anchor text are never sent to the remote server, whereas server parameters are. Some host sites and URL shorteners do not respect anchors as well as the server parameters, so we should support both until we know the consequences of moving parameters exclusively to the anchor. In cases where the parameter is specified as both a server parameter and an anchor parameter, the anchor parameter is ignored.

_Parameters Exclusive to the Anchor:_
* privlyLinkKey: This key is used to decrypt the ciphertext. It may also be placed in the server parameters, but doing so is discouraged since it provides the parameter to the remote server.

_Anchor and Server Parameters:_
* privlyInject1 (Required): Indicates the link is capable of being injected according to the [[Barn]] specification.
* privlyCiphertextURL: The injected web application fetches the ciphertext from this URL. If the URL is not specified, the ciphertext is assumed to be contained in the injected web application without the need for an additional request. The `privlyCiphertextURL` may have URL parameters, which will supersede the parameters found outside the privlyCiphertextURL.
* privlyBurntAfter: specifies a time in seconds in the Unix epoch until the content is likely destroyed on the remote server. Destruction of the content should result in a change of message, but not a request to the remote server for the content
* privlyBurntMessage: Display this message if the content was burnt, as ndicated by the burnAfter parameter.
* privlyPassiveMessage: Display this message when the extension is in passive mode.
* privlyPassive: Forces the link into passive mode 
* privlyExclude: Force the link to not be replaced or put into passive mode


