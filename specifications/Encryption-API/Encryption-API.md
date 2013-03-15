***Working Draft:*** This API's infrastructure is in the [nacl branch](https://github.com/privly/privly-chrome/tree/nacl) of the [Chrome Extension](https://github.com/privly/privly-chrome), but no public Injectable Applications currently make use of it.

The encryption API combines two layered APIs to form the cryptographic backbone of Privly. [[One API|Compiled-Library-API]] negotiates communication between the extension and the compiled library. [[The other|Injectable-Application-and-Extension-API]] API negotiates communication between [[injectable applications]] and the extension.

Extension developers should know the specifics of both the [Compiled library API](Compiled-Library-API) and the [[Extension API|Injectable-Application-and-Extension-API]], but injectable application developers only need to know the [[Extension API|Injectable-Application-and-Extension-API]].

<pre>
            Injectable Application                Compiled Library 
              and Extension API                        API
 ___________                       ___________                       ___________ 
|         | >--Crypto Request--> |           | >--Crypto Request--> |          |
| Inj.App |                      | Extension |                      | Compiled |
|         | &lt;-- Crypto Result--&lt; |           | &lt;-- Crypto Result--&lt; | Library  |
|_________|                      |___________|                      |__________|                                                            
</pre>

# Please Note

Access to the cryptographic API is provided from the ground up. First you should propose an [[injectable application|Injectable-Applications]] making use of functionality in the compiled library and we will work to provide new API calls into the library. 

A (non-exhaustive) checklist for deploying an application making use of public key cryptography applications on Privly:

* Cross-platform support
* Written threat model
* Peer Review
