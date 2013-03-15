***Working Draft:*** This API's infrastructure is in the [nacl branch](https://github.com/privly/privly-chrome/tree/nacl) of the [Chrome Extension](https://github.com/privly/privly-chrome), but no public Injectable Applications currently make use of it.

The compiled library API allows the extension Javascript code to access the compiled library's cryptographic primitives. Only the extension will be able to make calls to the library, [Injectable Applications](Injectable-Applications) will make requests to the compiled library only by requesting the operations from the extension.

The compiled library is currently stateless so the injectable applications will need to supply the keys for all its cryptographic operations. Future versions will allow for more local storage of credentials and keys.

The interface between the library and the extension uses serialized JSON strings handled by the [JsonCPP library](http://jsoncpp.sourceforge.net/). For the "hello world" of this interface, view [cryptography_library.cc](https://github.com/privly/privly-chrome/blob/nacl/library/cryptography_library.cc) in the Chrome Extension.
 