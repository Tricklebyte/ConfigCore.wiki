# IConfigurationBuilderExtensions.AddAPISource Method 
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
<br/><br/>**appId** String
<br/>Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId.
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
**config** String
<br/>   Name of Environment Variable containing the SQL Server connection string
<br/><br/>**appId** String
<br/>Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId.
<br/><br/>**optional** Boolean (optional)
<br/>**default: false** An exception will be thrown if the client is unable to connect to the database and execute the query.