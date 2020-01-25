# ConfigCore
Secure, Centralized configuration for .NET CORE applications
* API Client Configuration Source 
* SQL Server Configuration Source
* Encryption of sensitive configuration data at rest

## [ConfigCore.ApiSource](https://github.com/Tricklebyte/ConfigCore/wiki/API-Configuration-Source) - API Configuration Source/Provider
Custom IConfigurationProvider uses an HTTP client to retrieve configuration data from a REST API.
Extension methods on IConfigurationBuilder are used to add the API Configuration Source to the IConfigurationBuilder prior to calling Build. 
When the configuration is built, the API Provider will use an HTTP Client to retrieve key/value settings pairs from the API and add them to the configuration like any other configuration provider.

## [ConfigCore.DbSource](https://github.com/Tricklebyte/ConfigCore/wiki/Database-Configuration-Source) - Database Configuration Source/Provider
This custom configuration provider sources configuration data directly from a SQL Server database. Table and Column names follow convention-based defaults for ease of configuration, but may also be overridden for flexibility.

## [Environment Features](https://github.com/Tricklebyte/ConfigCore/wiki/Environment-Features)
ConfigCore provides support for three custom application environments in addition to the .NET CORE standard environments
* Local
* Test
* QA


