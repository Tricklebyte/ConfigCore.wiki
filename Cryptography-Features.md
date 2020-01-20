# Configuration Encryption/Decryption
It is sometimes desired to encrypt sensitive configuration data like connection strings and authentication secrets.
This should be done when the hosting environment is less secure or the data is extremely sensitive, and using a centralized configuration source is not possible.

* ConfigCore utilizes the Microsoft Data Protection API.
* Settings must first be encrypted using DPAPI, then stored in encrypted form. A sample console app, **CryptoConsole** is provided to encrypt settings. See project folder Samples\Cryptography\CrypoConsole
* When the application loads the configuration, the values will still be in encrypted form.
* The IConfiguration.Decrypt Extension method is called after the configuration is built to decrypt all encrypted values found in the configuration.  

## Encryption/Decryption Configuration Settings
All encrypting and decrypting clients require Configuration Section **ConfigOptions:Cryptography**
```json
"ConfigOptions": {
    "Cryptography": {
      "ClientScope": "SharedSecretForClientAccess",
      "EncValPrefix": "<(*_*)>",
      "KeyStore": "\\\\localhost\\Share\\temp-keys"
    }
  }
```
<br/>**ClientScope** string
<br/>  Client-based purpose string that is used to create the Data Protection Provider. The decrypting client must present the same ClientScope string as the encrypting client for the decryption operation to succeed. 
<br/><br/>**EncValPrefix** String
<br/> This string prefix is automatically added to the encrypted value after encryption, and automatically removed prior to decryption. It is used by the library to identify encrypted values in the configuration during the process of configuration decryption. If the encrypted value does not have the prefix, it will not be decrypted.
<br/><br/>**KeyStore** String
<br/>UNC shared folder path for key storage. All encrypting and decrypting clients require folder access. DPAPI automatically manages and protects the keys.

## Encryption Workflow using console application CryptoConsole
* Launch the sample console application [CryptoConsole](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/CryptoConsole)
<br/><br/>![image not found](https://github.com/Tricklebyte/ConfigCore/blob/master/img/CryptoConsole.png)

<br/>1. Enter **E** to ENCRYPT a value
<br/>2. Enter the setting name to encrypt (*ConnectionStrings:DefaultConnection*)
<br/>3. Enter the setting value to encrypt (*Server = (localdb)\\mssqllocaldb;Database=ConfigDb;Trusted_Connection=True;MultipleActiveResultSets=True;*)
<br/>4. Copy the encrypted value, including the Prefix, to your configuration setting source. 
<br/> **appsettings.json** 



