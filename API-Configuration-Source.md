 ## IConfigurationBuilderExtensions.AddAPISource Method 
 ## Overloads
Method parameters **routeParams** or **queryParams** may be used to apply search parameters when calling the Configuration API GET Method.  When an overload does not provide any search parameters, one route parameter will be added by default. The client assembly name will be used as the single route parameter. 
## AddApiSource (String, Boolean)
**Authentication Types:** Anonymous, Windows\
**Filter Type:** Default Route Parameter (client assembly name)\
<br/>Adds the ApiClient configuration source to the builder
```C#
public static IConfigurationBuilder AddApiSource(string configUrlVar, bool optional=false)
```

### Parameters
**configUrlVar** String\
Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**optional** Boolean
<br/>   Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (String, String[],Boolean)
**Authentication Types:** Anonymous, Windows\
**Filter Type:** Route Parameters\
<br/>Adds the ApiClient configuration source to the builder 

```C#
public static IConfigurationBuilder AddApiSource(string configUrlVar, string[] routeParams, bool optional=false)
```
### Parameters
**configUrlVar** String\
Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters.\
<br/>**routeParams** String[]
<br/>Route parameter strings will be added to the Configuration URL when calling the API. Route Parameters will be added in the order that they appear in the array 
<br/> *Configuration URL*/**routeParams[0]**/**routeParams[1]**/...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (String, Dictionary<string,string>,Boolean)
**Authentication Types:** Anonymous, Windows\
**Filter Type:** Query String Parameters\
<br/>Adds the ApiClient configuration source to the builder 

```C#
public static IConfigurationBuilder AddApiSource(string configUrlVar, Dictionary<string,string> queryParams, bool optional=false)
```

### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**queryParams** Dictionary<string,string>
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the Dictionary\
<br/>*BaseURL*/**?**{key0}**=**{value0}**&**{key1}**=**{value1} etc...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___
## AddApiSource (String, String, String, Boolean)
**Authentication Types:** ApiKey, Certificate\
**Filter Type:** Default Route Parameter (client assembly name)\
<br/> Adds the ApiClient configuration source to the builder

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar,  bool optional=false)
```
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
___

## AddApiSource (String, String, String, String[], Boolean)
**Authentication Types:** ApiKey, Certificate\
**Filter Type:** Route Parameters\
<br/> Adds the ApiClient configuration source to the builder

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar, string[] routeParams, bool optional=false)
```
### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/><br/>**routeParams** String[]
<br/>Route parameter strings will be added to the Configuration URL when calling the API. Route Parameters will be added in the order that they appear in the Dictionary.
<br/> *Configuration URL*/**routeParams[0]**/**routeParams[1]**/...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (String, String, String, Dictionary<string,string>, Boolean)
**Authentication Types:** ApiKey, Certificate\
**Filter Type:** Query String Parameters\
<br/> Adds the ApiClient configuration source to the builder

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar, Dictionary<string,string> queryParams, bool optional=false)
```
### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (ApiKey, Certificate)
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/><br/>**queryParams** Dictionary<string,string>
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the Dictionary\
<br/>*BaseURL*/**?**{key0}**=**{value0}**&**{key1}**=**{value1} etc...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___
## AddApiSource (String, String, String, String, Boolean)
**Authentication Types:** JwtBearer\
**Filter Type:** Default Route Parameter (client assembly name)\
<br/> Adds the ApiClient configuration source to the builder

```C#
AddApiSource(string configUrlVar, string authType, string jbAuthVar, string jbCientIdVar, string jbClientSecretVar, string jbClientScopeVar, string bool optional=false)
```
### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (JwtBearer)
<br/><br/>**authorityVar** String
<br/>Name of the Environment Variable containing the JwtBearer Authority URL.
<br/><br/>**clientIdVar** String
<br/>Name of the Environment Variable containing the JwtBearer client id.
<br/><br/>**clientSecretVar** String
<br/>Name of the Environment Variable containing the JwtBearer client secret.
<br/><br/>**clientScopeVar** String
<br/>Name of the Environment Variable containing the JwtBearer client scope.
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (String, String, String, String, String, String[], Boolean)
**Authentication Types:** JwtBearer\
**Filter Type:** Route Parameters\
<br/> Adds the ApiClient configuration source to the builder

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar, string[] routeParams, bool optional=false)
```
### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (JwtBearer)
<br/><br/>**authorityVar** String
<br/>Name of the Environment Variable containing the JwtBearer Authority URL.
<br/><br/>**clientIdVar** String
<br/>Name of the Environment Variable containing the JwtBearer client id.
<br/><br/>**clientSecretVar** String
<br/>Name of the Environment Variable containing the JwtBearer client secret.
<br/><br/>**clientScopeVar** String
<br/>Name of the Environment Variable containing the JwtBearer client scope.
<br/><br/>**routeParams** String[]
<br/>Route parameter strings will be added to the Configuration URL when calling the API. Route Parameters will be added in the order that they appear in the array.
<br/> *Configuration URL*/**routeParams[0]**/**routeParams[1]**/...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (String, String, String, String, String, Dictionary<string,string>, Boolean)
**Authentication Types:** JwtBearer\
**Filter Type:** Query String Parameters\
<br/> Adds the ApiClient configuration source to the builder

```C#
AddApiSource(string configUrlVar, string authType, string authSecretVar, Dictionary<string,string> queryParams, bool optional=false)
```
### Parameters
**configUrlVar** String
<br/>Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
<br/><br/>**authType** String
<br/>Client authentication method (JwtBearer)
<br/><br/>**authorityVar** String
<br/>Name of the Environment Variable containing the JwtBearer Authority URL.
<br/><br/>**clientIdVar** String
<br/>Name of the Environment Variable containing the JwtBearer client id.
<br/><br/>**clientSecretVar** String
<br/>Name of the Environment Variable containing the JwtBearer client secret.
<br/><br/>**clientScopeVar** String
<br/>Name of the Environment Variable containing the JwtBearer client scope.
<br/><br/>**queryParams** Dictionary<string,string>
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the Dictionary\
<br/>*BaseURL*/**?**{key0}**=**{value0}**&**{key1}**=**{value1} etc...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (IConfiguration, Boolean)
**Authentication Types:** All types\
**Filter Type:** Route Parameters or Query String Parameters\
Does not require host Environment Variables\
Accepts IConfiguration which may be built using other configuration providers. This *initial* IConfiguration is passed into the AddApiSource method as a parameter when building the actual application configuration.\

```C#
public static IConfigurationBuilder AddApiSource(IConfiguration config, bool optional=false)
```
### Parameters
**config** IConfiguration\
IConfiguration built from other configuration providers.\
Configuration Section **ConfigOptions:ApiSource** is required and allows configuration of all options.
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**

### Configuration Section ConfigOptions:ApiSource
**Example Authentication Type:** JwtBearer\
**Example Fiter Type:** Query String Parameters
```json
{
 "ConfigOptions": {
  "ApiSource": {
      "AuthType": "JwtBearer",
      
      "Authority": "https://demo.identityserver.io",
      "Clientid": "m2m.short",
      "ClientSecret": "secret",
      "ClientScope": "api",
      "ConfigUrlKey": null,
      "ConfigUrl": "https://localhost:5009/iapi/ConfigSettings/",
      "RouteParams": [],
      "QueryParams": {
        "AppId": "testhost",
        "IdList": "1,3,5"
      }
  }
}
```
####  Settings Descriptions
<br/> **AuthType** String - Client authentication method.\
Acceptable Values: Anon, Windows, Certificate, ApiKey, JwtBearer\
<br/>**AuthSecret** String (Used for AuthTypes Certificate and ApiKey only)\
This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.\
<br/>**Authority** String (Used for AuthType JwtBearer only)\
Url of IdentityServer\
<br/>**ClientId** String (Used for AuthType JwtBearer only)\
IdentityServer ClientId\
<br/>**ClientSecret** String (Used for AuthType JwtBearer only)\
IdentityServer Client Secret\
<br/>**ClientScope** String (Used for AuthType JwtBearer only)\
IdentityServer Client Scope\
<br/>**ConfigUrlKey** String\
Setting name that holds the base URL for the ConfigurationAPI\
Defaults to **ConfigOptions:ApiSource:ConfigUrl**\
May be used to override the default when the URL is stored elsewhere in the configuration.
<br/>**ConfigUrl** String\
The URL of the configuration API action method. Must include the full base address and method route without parameters. 
<br/>**routeParams** String[]
<br/> Route Parameters will be added to the Configuration API URL in the order that they appear in the array. When no Route or Query String Parameters are specified, one default route parameter will be added with the value of the client assembly name.
<br/>**QueryParams** Dictionary<string,string>\
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the Dictionary\
<br/>*BaseURL*/**?**{key0}**=**{value0}**&**{key1}**=**{value1} etc...\
<br/>**NOTE: QueryParams will be ignored when RouteParams are present.**
### Refer to the [Samples](https://github.com/Tricklebyte/ConfigCore/wiki/Samples) page for example Clients, APIs, and fully configured Solutions.

