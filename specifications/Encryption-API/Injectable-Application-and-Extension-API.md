## Extension API ##

***Working Draft:*** This has not yet been implemented

The extension API is exposed to the [injectable application](Injectable-Applications) by a convoluted mechanism involving firing DOM events, and the extension responds to the DOM events by posting a message to the application.

***

# Please Note

These operations serve as notes for Privly developers. Access to the cryptographic API is provided from the ground up. First you should propose an [[injectable application|Injectable-Applications]] making use of functionality in [NSS](http://www.mozilla.org/projects/security/pki/nss/) and we will work to provide new API calls into the library.

### Injectable Application Requesting Cryptographic Operations ###

The extension's API will be accessed by firing a `PrivlyAPI` event in the [Communication Channel](Communication-Channel). Applications firing these events should have a corresponding message listener as defined in the next section.

The supported events will be:

**AsymmetricEncryptString**  
This method will encrypt the string with what is commonly known as a public key. `asymmetricEncryptString` forms the command, and the strings `key` and `cleartext` take the values of a valid public key string, and any string, respectively.

> Event Type: PrivlyAPI  
> Custom Attribute: "PrivlyAPIRequestType" Value: "AsymmetricEncryptString"  
> Custom Attribute: "PrivlyCleartext" Value: The string needing encryption  
> Custom Attribute: "PrivlyPublicKey" Value: The public key  

**AsymmetricDecryptString**  
This method will decrypt content with what is commonly known as a private key. `asymmetricDecryptString` forms the command, and the strings `key` and `ciphertext` take the values of a valid private key string, and any string, respectively.

> Event Type: PrivlyAPI  
> Custom Attribute: "PrivlyAPIRequestType" Value: "AsymmetricDecryptString"  
> Custom Attribute: "PrivlyCiphertext" Value: The string needing decryption  
> Custom Attribute: "PrivlySymmetricKey" Value: The value used to derive a symmetric key  

**GenerateNewKeyPair**  
This method returns a newly generated public and private key, which may subsequently be used for encryption operations.

> Event Type: PrivlyAPI  
> Custom Attribute: "PrivlyAPIRequestType" Value: "GenerateNewKeyPair"  

**GenerateNewSymmetricKey**  
This method returns a newly generated symmetric key, which may subsequently be used for encryption operations. This command has no command_body.

> Event Type: PrivlyAPI  
> Custom Attribute: "PrivlyAPIRequestType" Value: "GenerateNewSymmetricKey"  
> Custom Attribute: "PrivlyGenerateNewKeyPair" Value: "true"  
> Custom Attribute: "PrivlySymmetricKey" Value: The value used to derive a symmetric key

**SymmetricKeyEncrypt**  
This method will encrypt content with a symmetric key. `symmetricEncryptString` forms the command, and the strings `key` and `cleartext` take the values of a symmetric key string, and any string, respectively.

> Event Type: PrivlyAPI  
> Custom Attribute: "PrivlyAPIRequestType" Value: "SymmetricKeyEncrypt"  
> Custom Attribute: "PrivlyCleartext" Value: The string needing encryption  
> Custom Attribute: "PrivlySymmetricKey" Value: The value used to derive a symmetric key

**SymmetricKeyDecrypt**  
his method will decrypt content with a symmetric key. `symmetricDecryptString` forms the command, and the strings `key` and `ciphertext` take the values of a symmetric key string, and any string, respectively.

> Event Type: PrivlyAPI  
> Custom Attribute: "PrivlyAPIRequestType" Value: "SymmetricKeyDecrypt"  
> Custom Attribute: "PrivlyCiphertext" Value: The string needing decryption  
> Custom Attribute: "PrivlySymmetricKey" Value: The value used to derive a symmetric key

The extension messages the results to the injectable application by posting a message (see: [communication channel](Communication-Channel)). Each of the potential responses for the events above are outlined below. The `messageSecret` is the communication secret as outlined in the [communication channel](Communication-Channel).

### Sending Results of Cryptographic Operations to the Injectable Application ###

The components of the message from the extension to the injectable application come in the following order:

* MessageSecret: The secret string that was messaged to the extension to initialize the [communication channel](Communication-Channel)
* cryptography request name: The name of the operation for which this message is returning
* Status code: a numeric code indicating the status of the cryptographic operation. 0 indicates no failure and there is assumed to be a single digit status code
* Body: The result of the cryptographic operation. If the operation was supplied with a key and/or text, the key will precede the text, which will precede the result.

An injectable application wishing to support these operations will have to define a message event listener and examine the message to determine which cryptographic operation is returning. The absence of break characters (characters separating each component of the message) makes it possible for the body to contain any sequence of characters. The injectable application will peel away the known portions of the message to yield the result of the cryptographic operations.

Status Codes:

* 0 - Success
* 1 - Generic Failure

**AsymmetricEncryptString**  
Successful String: `MessageSecretAsymmetricEncryptString0KeyCleartextCiphertext`  
Error String: `MessageSecretAsymmetricEncryptString1KeyCleartext`  

The body of the successful message includes:

* Key: The public key used to encrypt the text
* Cleartext: The text before it is encrypted
* Ciphertext: The text after encryption

**AsymmetricDecryptString**  
Successful String: `MessageSecretAsymmetricDecryptString0KeyCiphertextCleartext`  
Error String: `MessageSecretAsymmetricDecryptString1KeyCiphertext`  

The body of the successful message includes:

* Key: The private key used to decrypt the text
* Ciphertext: The text before decryption
* Cleartext: The text after it is decrypted

**GenerateNewKeyPair**  
Successful String: `MessageSecretGenerateNewKeyPair0PublicKey:PrivateKey`  
Error String: `MessageSecretGenerateNewKeyPair1`  

The body of the successful message includes:

* PublicKey: A key used to encrypt content
* PrivateKey: A key used to decrypt content

**GenerateNewSymmetricKey**  
Successful String: `MessageSecretGenerateNewSymmetricKey0Key`  
Error String: `MessageSecretGenerateNewSymmetricKey1`  

The body of the successful message includes:

* Key: The newly generated symmetric key

**SymmetricKeyEncrypt**  
Successful String: `MessageSecretSymmetricKeyEncrypt0KeyCleartextCiphertext`  
Error String: `MessageSecretSymmetricKeyEncrypt1KeyCleartext`  

The body of the successful message includes:

* Key: The key used to encrypt the content
* Cleartext: The unencrypted text
* Ciphertext: The encrypted text

**SymmetricKeyDecrypt**  
Successful String: `MessageSecretSymmetricKeyDecrypt0KeyCiphertextCleartext`  
Error String: `MessageSecretSymmetricKeyDecrypt1KeyCiphertext`  

The body of the successful message includes:

* Key: The key used to decrypt the content
* Ciphertext: The encrypted text
* Cleartext: The decrypted text

See also: [Encryption API](Encryption-API) and [Cryptography Library API](Compiled-Library-API)