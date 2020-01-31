 ## IConfigurationBuilderExtensions.AddAPISource Method 
 ## Overloads
<br/>***Note:*** 
<br/> Method parameter **AppId** is used as the search parameter when calling the Configuration API GET Method. The API should return settings for this client only based on the value of the appId. When an overload does not provide the appId parameter, the client assembly name will be used. 
 ## AddApiSource (IConfigurationBuilder, String)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 
```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string url)
```
### Authentication Types
Anonymous, Windows

### Parameters
**configUrlVar** String
<br/>   Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. (See [Api Requirements](https://github.com/Tricklebyte/ConfigCore/wiki/API-Requirements))
___

## AddApiSource (IConfigurationBuilder, String, Boolean)
Adds the ApiClient configuration source to the builder 
<br/>May be used when initializing the Host before any services have been initialized. 

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string urlKeyVar, bool optional)
```
**Authentication Types:** Anonymous, Windows

### Parameters
<br/>**configUrlVar** String
<br/>   Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**optional** Boolean
<br/>   Whether the configuration source is optional
___

## AddApiSource (IConfigurationBuilder, String, String)
Adds the ApiClient configuration source to the builder 
<br/> May be used when initializing the Host before any services have been initialized. 

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string configUrlVar, string appId)
```
**Authentication Types:** Anonymous, Windows 

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**appId** String
<br/>Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId.
___


## AddApiSource (String, String, Boolean)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string urlKeyVar, string appId, bool optional)
```
**Authentication Types:** Anonymous, Windows

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**appId** String
<br/>Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId.
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional
___


## AddApiSource (String, String, String)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar)
```
**Authentication Types:** ApiKey, Certificate

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This must be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
___


## AddApiSource (String, String, String, Boolean)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar)
```
**Authentication Types:** ApiKey, Certificate

### Parameters
<br/>**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/><br/> **optional** Boolean
<br/> Whether the configuration source is optional
___


## AddApiSource (String, String, String, String)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar, string appId)
```
**Authentication Types:** ApiKey, Certificate

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/><br/>**appId** String
<br/>Used to override the default search filter parameter (client assembly name) when calling the API. The API should return settings for this client only, based on the value of AppId. 
___

## AddApiSource (String, String, String, String, Bool)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar, string appId, bool optional)
```
<br/> **Authentication Types:** ApiKey, Certificate

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/><br/>**appId** String
<br/>Used to override the default search filter parameter (client assembly name) when calling the API. The API should return settings for this client only, based on the value of AppId. 
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional

### Refer to the [Samples](https://github.com/Tricklebyte/ConfigCore/wiki/Samples) page for example Clients, APIs, and fully configured Solutions.

