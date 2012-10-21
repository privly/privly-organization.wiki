# Encryption API #

***Working Draft:*** This has not yet been implemented

[Injectable applications](Injectable-Applications) are granted access to the encryption API based on the permissions defined by the user, and how much Privly developers trust the injectable application to protect the cryptographic content and keys. Initially applications will either have complete or no access to the API, but we will layer on more controls as the system matures. There are two layers to the encryption API. First the compiled library presents access to the cryptographic primitives and key locker, which are accessed and permissioned by the extension API which is the Javascript layer between the compiled library and the injectable applications. 

## Compiled Library API ##

The compiled library will provide the low-level operations for the extensions. Only the extensions will be able to make calls to the library, [Injectable Applications](Injectable-Applications) will make requests to the compiled library via the Extension API (see below). The library will be built with Mozilla's [NSS](http://www.mozilla.org/projects/security/pki/nss/) library.

The compiled library will provide the following operations. Additional operations will be exposed in subsequent versions.
 
> **asymmetricEncryptString**(string `key`, string `cleartext`): returns string `ciphertext`

>> This method will encrypt the string with what is commonly known as a public key. The key may or may not be publicly known because it is supplied by the injectable-application as a string.

> **asymmetricDecryptString**(string `key`, string `ciphertext`): returns string `cleartext`

>> This method will decrypt content with what is commonly known as a private key. The key must be supplied by the injectable-application.

> **generateNewKeyPair**(): returns string `publickey:privatekey`

>> This method is used to generate a new key pair. The public and private keys are separated by a colon.

> **generateNewSymmetricKey**(): returns string `symmetrickey`

>> This method is used to generate a new symmetric key.

> **symmetricKeyEncrypt**(string `key`, string `cleartext`): returns string `ciphertext`

>> This method is used to encrypt content based on a supplied symmetric key.

> **symmetricKeyDecrypt**(string `key`, string `ciphertext`): returns string `cleartext`

>> This method is used to decrypt content based on a supplied symmetric key.

TODO: Define user session management, key import/export, key locker-ing. We can start without these operations and use the stateless calls, but they will be critical for the trust infrastructure moving forward. Once we define and implement the key management functionality, we will expose these function calls:

> **currentUserPublicKey**(): returns string `key`

>> This method returns the public key associated with the current user.

> **decryptWithPrivateKey**(string `ciphertext`): returns string `cleartext`

>> This method will decrypt the content with the private key associated with the current user.

## Extension API ##

Every browser has its own permission and sandboxing system, but they at least have a method of passing messages from injected applications to the extension level. API requests sent by non-permissioned/non-injectable applications will be ignored. The extension API will support a single function (many browsers only support message passing of a single string):

**privlyAPI**(string `command:command_body`): returns string `status:return_body`

> This function is called by an injectable application. It dispatches requests to the compiled API based on the permissions of the injectable application sending the request. A return status of 0 indicates success, whereas nonzero statuses indicate a failure state.

This function will be responsible for permissioning requests to the compiled library, and returning results from the compiled library's API.

## Command:command_body pairs

Command and command_body pairs are sent to the extension from the injectable applications via the `privlyAPI` message function as a single string. The command and command_body pairs are represented by a single string to support the message passing interface between browsers and extensions.

> **asymmetricEncryptString:key:cleartext** returns string `0:key:cleartext:ciphertext`

>> This method will encrypt the string with what is commonly known as a public key. `asymmetricEncryptString` forms the command, and the strings `key` and `cleartext` take the values of a valid public key string, and any string, respectively.

> **asymmetricDecryptString:key:ciphertext** returns string `0:key:ciphertext:cleartext`

>> This method will decrypt content with what is commonly known as a private key. `asymmetricDecryptString` forms the command, and the strings `key` and `ciphertext` take the values of a valid private key string, and any string, respectively.

> **generateNewKeyPair** returns string `0:public_key:private_key`

>> This method returns a newly generated public and private key, which may subsequently be used for encryption operations. This command has no command_body.

> **symmetricEncryptString:key:cleartext** returns string `0:key:cleartext:ciphertext`

>> This method will encrypt content with a symmetric key. `symmetricEncryptString` forms the command, and the strings `key` and `cleartext` take the values of a symmetric key string, and any string, respectively.

> **symmetricDecryptString:key:ciphertext** returns string `0:key:ciphertext:cleartext`

>> This method will decrypt content with a symmetric key. `symmetricDecryptString` forms the command, and the strings `key` and `ciphertext` take the values of a symmetric key string, and any string, respectively.

> **generateNewKey** returns string `0:key`

>> This method returns a newly generated symmetric key, which may subsequently be used for encryption operations. This command has no command_body.