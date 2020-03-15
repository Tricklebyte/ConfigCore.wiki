 ## IConfigurationBuilderExtensions.AddAPISource Method 
 ## Overloads
<br/>***Note:*** 
<br/> Method parameters **routeParams** or **queryParams** may be used to apply search parameters when calling the Configuration API GET Method.  When an overload does not provide any search parameters, one route parameter will be added by default. The client assembly name will be used as the single route parameter. 

## AddApiSource (IConfigurationBuilder, String, Boolean)
Adds the ApiClient configuration source to the builder 
<br/>May be used when initializing the Host before any services have been initialized. 

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string urlKeyVar, bool optional=false)
```
**Authentication Types:** Anonymous, Windows
**Filter Type:** Default Route Parameter (client assembly name)

### Parameters
<br/>**configUrlVar** String
<br/>   Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**optional** Boolean
<br/>   Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (IConfigurationBuilder, String, String[],Boolean)
Adds the ApiClient configuration source to the builder 
<br/> May be used when initializing the Host before any services have been initialized. 

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string configUrlVar, string[] routeParams, bool optional=false)
```
**Authentication Types:** Anonymous, Windows 
**Filter Type:** Route Parameters

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**routeParams** String[]
<br/>Route parameter strings will be added to the Configuration URL when calling the API. Route Parameters will be added in the order that they appear in the array 
<br/> *Configuration URL*/**routeParams[0]**/**routeParams[1]**/...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (IConfigurationBuilder, String, Dictionary<string,string>,Boolean)
Adds the ApiClient configuration source to the builder 
<br/> May be used when initializing the Host before any services have been initialized. 

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string configUrlVar, Dictionary<string,string> queryParams, bool optional=false)
```
**Authentication Types:** Anonymous, Windows 
**Filter Type:** Query Parameters

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**queryParams** Dictionary<string,string>[]
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the array 
<br/> *Configuration URL*/?**queryParams[0].Key**=**queryParams[0].Value**&**queryParams[1].Key**=**queryParams[1].Value**...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___
## AddApiSource (String, String, String, String[], Bool)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar,  bool optional=false)
```
**Authentication Types:** ApiKey, Certificate\
**Filter Type:** Default Route Parameter (client assembly name)
### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**

## AddApiSource (String, String, String, String[], Bool)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar, string[] routeParams, bool optional=false)
```
**Authentication Types:** ApiKey, Certificate\
**Filter Type:** Route Parameters
### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/><br/>**routeParams** String[]
<br/>Route parameter strings will be added to the Configuration URL when calling the API. Route Parameters will be added in the order that they appear in the array 
<br/> *Configuration URL*/**routeParams[0]**/**routeParams[1]**/...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**


### Refer to the [Samples](https://github.com/Tricklebyte/ConfigCore/wiki/Samples) page for example Clients, APIs, and fully configured Solutions.

