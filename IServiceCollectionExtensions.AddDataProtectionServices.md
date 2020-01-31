## Adds Cryptography services to DI
* Creates Singleton for DataProtectionProvider using configuration section **ConfigOptions:Cryptography**
* Creates Singleton for ICryptoHelper using the DataProtectionProvider 
```c#
 public static void AddDataProtectionServices(IServiceCollection services, IConfiguration config)
```
## Parameters
**config** IConfiguration
<br/> Instance of IConfiguration - must contain configuration section **ConfigOptions:Cryptography**
<br> These settings are required to initialize cryptography services so they must be in plain text. 
```json
{
"ConfigOptions": {
    "Cryptography": {
      "ClientScope": "SharedSecretForClientAccess",
      "EncValPrefix": "<(*_*)>",
      "KeyStore": "\\\\localhost\\Share\\temp-keys"
    }
  }
}
```
<br/>**ClientScope** string
<br/>  Client-based purpose string that is used to create the Data Protection Provider. The decrypting client must present the same ClientScope string as the encrypting client for the decryption operation to succeed. 
<br/><br/>**EncValPrefix** String
<br/> This string prefix is automatically added to the encrypted value after encryption, and automatically removed prior to decryption. It is used by the library to identify encrypted values in the configuration during the process of configuration decryption. If the encrypted value does not have the prefix, it will not be decrypted.
<br/><br/>**KeyStore** String
<br/>UNC shared folder path for key storage. All encrypting and decrypting clients require folder access. DPAPI automatically manages and protects the keys. This shared UNC folder is required for the examples and unit tests in this project. 
