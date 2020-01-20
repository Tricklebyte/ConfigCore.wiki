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

### ENCRYPT
*




## ICryptoHelper interface 
Namespace: ConfigCore.Cryptography.CryptoHelper
<br/> Assembly : ConfigCore.dll

### Helper class handles low-level encryption and decryption operations.
* Used by sample console app, **ConfigCore.CryptoConsole**, to encrypt settings.
* Also used by **IConfiguration.Decrypt** extension method to decrypt all encrypted settings found in the built configuration.

#### Constructor
```C#
 public CryptoHelper(IDataProtectionProvider provider)
```
### Parameters
<br/>provider **IDataProtectionProvider**
