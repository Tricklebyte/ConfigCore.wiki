# IConfigurationBuilderExtensions.AddDbSource Method 
## Default Settings
Where an overload does not supply a specific parameter, the following defaults will apply. 
<br/> All defaults may be overridden by using the [IConfiguration input parameter overload](https://github.com/Tricklebyte/ConfigCore/wiki/Database-Configuration-Source#adddbsource-iconfigurationbuilder-iconfiguration-boolean)
<br/>
<br/> **Tablename** = ConfigSetting
<br/> Database table name where the configuration setting data is stored 
<br/>
<br/>**KeyCol** = SettingKey
<br/> Database table column name for the configuration setting key 
<br/>
<br/>**ValCol** = SettingValue
<br/> Database table column name for the configuration setting value
<br/>
<br/>**AppIdCol** = AppId
<br/> Database table column name used to identify the client application
<br/>
<br/>**AppIdVal** = Calling Assembly *(Client Application Project Name)*
<br/> Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId.
<br/>
<br/>**SqlCommandTimeout** = 0
<br/> Timeout value in seconds used by the SQL Command. (0 = infinite)
## Overloads
## AddDbSource (IConfigurationBuilder, String)
Adds the DbClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 
<br/> The calling assembly name (client project name) will be used as the default **AppId**. 
```C#
public static IConfigurationBuilder AddDbSource(this IConfigurationBuilder builder, string connStringVar)
```

### Parameters
**connStringVar** String
<br/>   Name of Environment Variable containing the SQL Server connection string
___

## AddDbSource (IConfigurationBuilder, String,  Boolean)
Adds the DbClient configuration source to the builder 
<br/> May be used when initializing the Host before any services have been loaded by DI. 

```C#
public static IConfigurationBuilder AddDbSource(this IConfigurationBuilder builder, string connStringVar, bool optional)
```

### Parameters
**connStringVar** String
<br/>   Name of Environment Variable containing the SQL Server connection string
<br/><br/>**optional** Boolean
<br/>When false, an exception will be thrown if the client is unable to connect to the database and execute the query.
___
## AddDbSource (IConfigurationBuilder, String, String)
Adds the DbClient configuration source to the builder 
<br/> May be used when initializing the Host before any services have been loaded by DI. 

```C#
public static IConfigurationBuilder AddDbSource(this IConfigurationBuilder builder, string connStringVar, string appId)
```

### Parameters
**connStringVar** String
<br/>   Name of Environment Variable containing the SQL Server connection string
<br/><br/>**appId** String
<br/>Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId.
___

## AddDbSource (IConfigurationBuilder, String, String, Boolean)
Adds the DbClient configuration source to the builder 
<br/> May be used when initializing the Host before any services have been loaded by DI. 

```C#
public static IConfigurationBuilder AddDbSource(this IConfigurationBuilder builder, string connStringVar, string appId, bool optional)
```

### Parameters
**connStringVar** String
<br/>   Name of Environment Variable containing the SQL Server connection string
<br/><br/>**appId** String
<br/>Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId.
<br/><br/>**optional** Boolean
<br/>When false, an exception will be thrown if the client is unable to connect to the database and execute the query.
___

## AddDbSource (IConfigurationBuilder, IConfiguration, [Boolean])
Adds the DbClient configuration source to the builder 
<br/> May be used when initializing the Host before any services have been loaded by DI. 

```C#
public static IConfigurationBuilder AddDbSource(this IConfigurationBuilder builder, IConfiguration config, bool optional = false)
```
### Parameters
**config** IConfiguration
<br/>   IConfiguration 
<br/> Implementation of IConfiguration - must contain configuration section **ConfigOptions:DbSource**
<br/><br/>**optional** Boolean (optional)
<br/>**default: false** An exception will be thrown if the client is unable to connect to the database and execute the query.
### Configuration Section ConfigOptions:DbSource
```json
{
"ConfigOptions": {
    "DbSource": {
     "ConnString": "Server = (localdb)\\mssqllocaldb;Database=ConfigDb;Trusted_Connection=True;MultipleActiveResultSets=True;",
      "TableName": "ConfigSetting",
      "KeyCol": "SettingKey",
      "ValCol": "SettingVal",
      "AppIdCol": "AppId",
      "AppIdVal": "CustomAppName",
      "SqlCommandTimeout": "0",	
    }
  }
}
```
#### Refer to the [Db Config Client Sample Project](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/ConfigDbClient) for a fully configured example.
#### SQL Setup scripts are also provided in the [Samples/SQL](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/ConfigDbClient/SQL) directory.