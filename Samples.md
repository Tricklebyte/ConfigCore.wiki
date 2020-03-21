## [Sample Apis](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/APIs)
ConfigCore api sample projects for four different authentication types. 
Apis demonstrate controller methods and authentication settings required to support ConfigCore clients.

## [Sample Clients](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients) 
ConfigCore client sample projects are provided to demonstrate different features and authentication types. 
* [Api Clients](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients) configured for four different authentication types.
* [Db Client](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/ConfigDbClient) uses SQL Server without Entity Framework.
* [Encrypted Config Client](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/EncryptedConfigClient) decrypts encrypted settings after configuration build.


## [Quickstart Solutions](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts)
* [ApiConfig_Anonymous](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/ApiConfig_Anonymous) <br/> Basic example of the configuration api and client using anonymous authentication. The client application builds its configuration using data obtained from the api and displays it on the main screen.
* [ApiConfig_ApiKey](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/ApiConfig_ApiKey) <br/> Example Configuration API and client solution using ApiKey Authentication
* [ApiConfig_Certificate](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/ApiConfig_Certificate) 
<br/> Example Configuration API and client solution using Client Certificate authentication
<br/> Example Certificates and Powershell scripts are located in the [Samples/Cryptography/Certificates](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/Certificates) folder.
* [ApiConfig_JwtBearer](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/ApiConfig_JwtBearer) <br/> Example Configuration API and client solution using JwtBearer Authentication
* [ApiConfig_Windows](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/ApiConfig_Windows) <br/> Example Configuration API and client solution using Windows authentication
* [DbConfig](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/DbConfig) <br/> Example SQL Database Configuration Client using localdb
<br/>The SQL Setup Scripts used to create and populate the example the database are provided in directory: [Samples\SQL](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/SQL)
* [EncryptedConfig](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts/EncryptedConfig) <br/> Example Encrypted Configuration Client <br/> The appsettings.jon file contains an encrypted connection string. After the configuration is built, the connection string will be decrypted and displayed in the Client UI in plaintext form.
## [Cryptography Samples](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography)
* The [Certificates](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/Certificates) used in the examples, and the [Powershell Scripts](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/Certificates/Powershell) used to create them, are provided.
* [CryptoConsole](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Crytography/CryptoConsole) - This interactive console application is ready to use for encrypting app settings that can later be decrypted by ConfigCore clients.