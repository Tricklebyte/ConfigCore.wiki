Used to perform low-level cryptography operations
```C#
public class CryptoHelper : ICryptoHelper
```
Implements [ICryptoHelper](https://github.com/Tricklebyte/ConfigCore/wiki/ICryptoHelper-Interface)
# Constructors
Initializes a new [CryptoHelper](https://github.com/Tricklebyte/ConfigCore/wiki/CryptoHelper-Class)
```C#
public CryptoHelper(IDataProtectionProvider provider)
```
### Parameters
**provider** Microsoft.AspnetCore.DataProtection.IDataProtectionProvider
<br/><br/> The IDataProtectionProvider must be initialized using extension method [IServiceCollection.AddDataProtectionServices](https://github.com/Tricklebyte/ConfigCore/wiki/IServiceCollectionExtensions.AddDataProtectionServices)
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
### Returns
**String**
<br/>The ciphertext value of the encrypted setting, including the encrypted value prefix
___
## Unprotect(String, String, String)
Decrypts a setting value using the setting key as the purpose string.
```c#
 string Unprotect(string settingName, string encryptedText,string encValPrefix);
```
### Parameters
**settingName** String
<br/>The full key of the setting to be decrypted
<br/><br/>**plainText** String
<br/>The cipher-text value of the setting to be decrypted
<br/><br/>**encValPrefix** String
<br/>The prefix to be removed from the ciphertext string prior to decryption. 
### Returns
**String**
<br/>The plaintext value of the encrypted setting
___
## AddEncValPrefix(String, String)
Adds the prefix to the ciphertext after encryption
```c#
 string AddEncValPrefix(string encValPrefix, string encryptedValue)
```
### Parameters
**encValPrefix** String
<br/>The prefix used to identify encrypted values
<br/><br/>**encryptedValue** String
<br/>The encrypted value string without prefix
### Returns
**String**
<br/>The concatenation of the **encValPrefix** and **encryptedValue** parameters
___
## RemoveEncValPrefix(String, String)
Removes the prefix value from the setting string prior to decryption. Decryption will fail if the prefix is not removed first.
```c#
 string RemoveEncValPrefix(string encValPrefix, string encryptedValue)
```
### Parameters
**encValPrefix** String
<br/>The prefix used to identify encrypted values
<br/><br/>**encryptedValue** String
<br/>The full cipher-text value of the setting to be decrypted including prefix
### Returns
**String**
<br/>The **encryptedValue** base string without the encrypted value prefix. 
