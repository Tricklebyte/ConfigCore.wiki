Used to perform low-level cryptography operations
```C#
public class CryptoHelper : ICryptoHelper
```
Implements [ICryptoHelper](https://github.com/Tricklebyte/ConfigCore/wiki/ICryptoHelper-Interface)
## Constructors
Initializes a new [CryptoHelper](https://github.com/Tricklebyte/ConfigCore/wiki/CryptoHelper-Class)
```C#
public CryptoHelper(IDataProtectionProvider provider)
```
### Parameters
**provider** Microsoft.AspnetCore.DataProtection.IDataProtectionProvider
<br/><br/> The IDataProtectionProvider must be initialized using extension method IServiceCollection.AddDataProtection
### Methods
