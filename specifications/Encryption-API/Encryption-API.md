# Encryption API #

***Working Draft:*** This has not yet been implemented

The encryption API combines two layered APIs to form the cryptographic backbone of Privly. [One API](Compiled-Library-API) negotiates communication between the extension and the compiled library. [The other](Extension-API) API negotiates communication between [injectable applications](Injectable-Applications) and the extension.

[Injectable applications](Injectable-Applications) are granted access to the encryption API based on the permissions defined by the user, and how much Privly developers trust the injectable application to protect the cryptographic content and keys. Initially applications will either have complete or no access to the API based on the [Whitelist](Whitelist) status of the domain delivering the content, but we will layer on more controls as the system matures.

**Process Overview**

1. The [injectable application](Injectable-Applications) fires a [secret message event](Communication-Channel) to initialize secure communication between the extension and the application.
1. The extension [messages](Communication-Channel) the [injectable application](Injectable-Applications) starting content (if any)
1. The [injectable application](Injectable-Applications) makes cryptography API requests to the extension.
1. The extension passes properly [permissioned cryptography calls](Compiled-Library-API) onto the compiled library.
1. The compiled library returns the result of the cryptographic operation to the extension.
1. The extension posts a message to the injectable application containing the result of the cryptographic operation.
1. The [injectable application](Injectable-Applications) posts a [resize message](Iframe-Resizing).

## The Details ##

Extension developers should know the specifics of both the [Compiled library API](Compiled-Library-API) and the [Extension API](Extension-API), but injectable application developers only need to know the [Extension API](Extension-API).
