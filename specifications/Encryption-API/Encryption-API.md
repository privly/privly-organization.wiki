# Encryption API #

***Working Draft:*** This has not yet been implemented

The encryption API combines two layered APIs to form the cryptographic backbone of Privly. [[One API|Compiled-Library-API]] negotiates communication between the extension and the compiled library. [[The other|Injectable-Application-and-Extension-API]] API negotiates communication between [[injectable applications]] and the extension.

**Process Overview**

1. The [[injectable application|Injectable-Applications]] fires a [[secret message event|Communication-Channel]] to initialize secure communication between the extension and the application.
1. The extension [[messages|Communication-Channel]] the [[injectable application|Injectable-Applications]] starting content (if any)
1. The [[injectable application|Injectable-Applications]] makes cryptography API requests to the extension.
1. The extension passes properly [[permissioned cryptography calls|Compiled-Library-API]] onto the compiled library.
1. The compiled library returns the result of the cryptographic operation to the extension.
1. The extension posts a message to the injectable application containing the result of the cryptographic operation.
1. The [[injectable application|Injectable-Applications]] posts a [[resize message|Iframe-Resizing]].

## The Details ##

Extension developers should know the specifics of both the [Compiled library API](Compiled-Library-API) and the [Extension API](Extension-API), but injectable application developers only need to know the [Extension API](Extension-API).

# Please Note

Access to the cryptographic API is provided from the ground up. First you should propose an [[injectable application|Injectable-Applications]] making use of functionality in [NSS](http://www.mozilla.org/projects/security/pki/nss/) and we will work to provide new API calls into the library.