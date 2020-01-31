## IConfigurationExtensions.Decrypt Method

## Decrypt(IConfiguration, ICryptoHelper)
Searches the IConfiguration for setting values that begin with the Encrypted Value Prefix and decrypts them using the ICryptoHelper
```c#
 public static void AddDataProtectionServices(IConfiguration Config, ICryptoHelper cryptoHelper)
```
## Parameters
**cryptoHelper** ICryptoHelper
<br/> The ICryptoHelper which will be used for decryption