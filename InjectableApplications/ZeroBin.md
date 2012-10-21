# Status and Overview

ZeroBin encrypts the content in the browser using Javascript before sending it to the remote server for storage. The decryption key is then added to the anchor of the URL before it is inserted into the host page. The anchor is never shared with the remote server, so it is never able to read the decrypted text. In order to read the content, users must have both the link, and the ciphertext.

We modified the ZeroBin application to work with the Privly [[URL Specification|URL-Specification]]. It now places the ciphertext URL onto the anchor with the decryption key. This change removed ZeroBin's dependence on server rendering.

Once we finish refining the implementation via the [Privly-Web](https://github.com/privly/privly-web) content server, we will start packaging the application directly into the extensions.

For More Information:

* [The Privly Fork of ZeroBin](https://github.com/privly/ZeroBin)
* [The Original Documentation of ZeroBin](http://sebsauvage.net/wiki/doku.php?id=php:zerobin)

## Which Systems Have Access to What

 We list which components have access to particular pieces of information below:

* Content Server (Privly or similar party)
 * Ciphertext
* Host Page
 * Link Key
* [Injectable Application](Injectable Applications) - Posting
 * Cleartext
 * Link Key
 * Ciphertext
* [Injectable Application](Injectable Applications) - Reading, non-permissioned
 * Link Key
* [Injectable Application](Injectable Applications) - Reading, permissioned
 * Cleartext
 * Ciphertext
 * Link Key
* Extension
 * Cleartext
 * Ciphertext
 * Link Key
* Encryption Library
 * Nothing

## Posting Process (Encryption)

This is the high level process for posting content by the content server.

1. (User Action) The user types the content into the [[Posting Application]], selects which identities they want to share with, and submits the form.
1. The application generates a new symmetric key in Javascript, and encrypts the content with the key in Javascript.
1. The application sends the encrypted content to the remote server.
1. The content server then returns a URL for the content, to which the application adds the key in the anchortext before placing the link into the host page

### Cryptography API Function Calls

* None

### HTTPS Requests

The following network requests will be made by the application:

* Get user sharing lists and CSRF token
* Post Ciphertext and sharing list

## Viewing Process (Decryption)

This is the high level process for decrypting content by users who have permission to view the content.

1. Request the ciphertext
1. Decrypt the content with the link key attached to the anchor of the URL

### Cryptography API Function Calls

* None
 
### HTTPS Requests

The following network requests will be made by the application:

* Get Content
