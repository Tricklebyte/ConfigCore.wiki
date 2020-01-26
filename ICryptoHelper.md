Performs low-level cryptography operations and manages the encrypted value prefix
# Methods
## Protect(String, String, String) 
Encrypts a setting value using the setting key as the purpose string.
```c#
 string Protect(string settingName, string plainText,string encValPrefix);
```
### Parameters
**settingName** String
<br/>The full key of the setting to be encrypted
<br/><br/>**plainText** String
<br/>The plain-text value of the setting to be encrypted
<br/><br/>**encValPrefix** String
<br/>The prefix to be added to the ciphertext string after encryption. This prefix will be used by the client to identify encrypted settings in order to decrypt them.
## Unprotect(String, String, String)
Decrypts a setting value using the setting key as the purpose string.
```c#
 string Unprotect(string settingName, string encryptedText,string encValPrefix);
```
### Parameters
**settingName** String
<br/>The full key of the setting to be encrypted
<br/><br/>**plainText** String
<br/>The cipher-text value of the setting to be decrypted
<br/><br/>**encValPrefix** String
<br/>The prefix to be removed from the ciphertext string prior to decryption. 
## Add EncValPrefix(String, String)
```c#
 string AddEncValPrefix(string encValPrefix, string encryptedValue)
```
### Parameters
**settingName** String
<br/>The full key of the setting to be encrypted
<br/><br/>**plainText** String
<br/>The cipher-text value of the setting to be decrypted
## Remove EncValPrefix(String, String)
