## [Sample Apis](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/APIs)
ConfigCore api sample projects for four different authentication types. 
Apis demonstrate controller methods and authentication settings required to support ConfigCore clients.

## [Sample Clients](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients) 
ConfigCore client sample projects are provided to demonstrate different features and authentication types. 
* [Api Clients](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients) configured for four different authentication types.
* [Db Client](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/ConfigDbClient) uses SQL Server without Entity Framework.
* [Encrypted Config Client](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/EncryptedConfigClient) decrypts encrypted settings after configuration build.
## [Cryptography Samples](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Cryptography)
* The [Certificates](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/Certificates) used in the examples, and the [Powershell Scripts](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/Certificates/Powershell) used to create them, are provided.
* [CryptoConsole](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/CryptoConsole) - This interactive console application is ready to use for encrypting app settings that can later be decrypted by ConfigCore clients.

## [Quickstart Solutions](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts)
* [1-ApiConfig_Anonymous](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/1-ApiConfig_Anonymous) <br/> Basic example of the configuration api and client using anonymous authentication. The client application builds its configuration using data obtained from the api and displays it on the main screen.
* [2-ApiConfig_ApiKey](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/2-ApiConfig_ApiKey) <br/> Example Configuration API and client solution using ApiKey Authentication
* [3-ApiConfig_Certificate](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/3-ApiConfig_Certificate) 
<br/> Example Configuration API and client solution using Client Certificate authentication
<br/> Example Certificates and Powershell scripts are located in the [Samples/Cryptography/Certificates](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/Certificates) folder.
* [4-ApiConfig_Windows](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/4-ApiConfig%20Windows) <br/> Example Configuration API and client solution using Windows authentication
* [5-DbConfig](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/5-DbConfig) <br/> Example SQL Database Configuration Client using localdb
<br/>The SQL Setup Scripts used to create and populate the example the database are provided in directory: [Samples\SQL](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/SQL)
* [6-EncryptedConfig](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/6-EncryptedConfig) <br/> Example Encrypted Configuration Client <br/> The appsettings.jon file contains an encrypted connection string. After the configuration is built, the connection string will be decrypted and displayed in the Client UI in plaintext form.