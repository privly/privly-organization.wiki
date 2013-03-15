***Working Draft:*** This API's infrastructure is in the [nacl branch](https://github.com/privly/privly-chrome/tree/nacl) of the [Chrome Extension](https://github.com/privly/privly-chrome), but no public Injectable Applications currently make use of it.

The extension API is exposed to the [injectable application](Injectable-Applications) by [[firing DOM events|Communication Channel]] that are captured by extensions. The extension responds to the DOM events by posting a message to the application in compliance with the [[communication channel specification|Communication Channel]].

This mechanism is used so that remotely served applications can trust the messages sent to them by browser extensions.

Injectable application developers are responsible for responding to the messages sent by the extensions found in [[the communications channel|Communication Channel]] specification, but there are currently no APIs exposed to the injectable apps. You are free to implement new API calls on the stack, but to gain wider adoption, it is recommended that you contact the mailing list or the Privly developers on IRC.

See also: [[Compiled Library API]]
