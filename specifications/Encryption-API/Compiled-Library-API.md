## Compiled Library API ##

***Working Draft:*** This has not yet been implemented

The compiled library API allows the extension Javascript code to access the compiled library's cryptographic primitives. Only the extension will be able to make calls to the library, [Injectable Applications](Injectable-Applications) will make requests to the compiled library only by requesting the operations from the extension. The library will be built with Mozilla's [NSS](http://www.mozilla.org/projects/security/pki/nss/) library.

The compiled library is currently stateless so the injectable applications will need to supply the keys for all its cryptographic operations. Future versions will allow for more local storage of credentials and keys.

For information on how injectable applications can request these cryptographic operations, read about the [Extension API](Extension-API).

The compiled library will provide the following operations. Additional operations will be exposed in subsequent versions.

**AsymmetricEncryptString**(string `key`, string `cleartext`): returns string `ciphertext`  
This method will encrypt the string with what is commonly known as a public key. The key may or may not be publicly known because it is supplied by the injectable-application as a string.

**AsymmetricDecryptString**(string `key`, string `ciphertext`): returns string `cleartext`  
This method will decrypt content with what is commonly known as a private key. The key must be supplied by the injectable-application.

**GenerateNewKeyPair**(): returns string `publickey:privatekey`  
This method is used to generate a new key pair. The public and private keys are separated by a colon.

**GenerateNewSymmetricKey**(): returns string `symmetrickey`  
This method is used to generate a new symmetric key.

**SymmetricKeyEncrypt**(string `key`, string `cleartext`): returns string `ciphertext`  
This method is used to encrypt content based on a supplied symmetric key.

**SymmetricKeyDecrypt**(string `key`, string `ciphertext`): returns string `cleartext`  
This method is used to decrypt content based on a supplied symmetric key.

## Future Versions ##

We plan to expose additional operations in this API in the future, including at least the next two operations.

**currentUserPublicKey**(): returns string `key`  
This method returns the public key associated with the current user.

**decryptWithPrivateKey**(string `ciphertext`): returns string `cleartext`  
This method will decrypt the content with the private key associated with the current user.

See also: [Encryption API](Encryption-API) and [Extension API](Extension-API)
