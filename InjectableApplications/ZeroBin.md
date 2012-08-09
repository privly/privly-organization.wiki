***Status:*** Under development

ZeroBin encrypts the content in the browser using Javascript before sending it to the remote server for storage. The decryption key is then added to the anchor of the URL before it is inserted into the host page. The anchor is never shared with the remote server, so it is never able to read the decrypted text. In order to read the content, users must have both the link, and the ciphertext.

We modified the ZeroBin application to work with the Privly [[URL Specification|URL-Specification]]. It now places the ciphertext URL onto the anchor with the decryption key. This change removed ZeroBin's dependence on server rendering.

Once we finish refining the implementation via the [Privly-Web](https://github.com/privly/privly-web) content server, we will start packaging the application directly into the extensions.

For More Information:
* [The Privly Fork of ZeroBin](https://github.com/privly/ZeroBin)
* [The Original Documentation of ZeroBin](http://sebsauvage.net/wiki/doku.php?id=php:zerobin)
