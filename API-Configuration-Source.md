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
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the Dictionary
<br/> *Configuration URL*/?**queryParams.ElementAt[0].Key**=**queryParams.ElementAt[0].Value**&**queryParams.ElementAt[1].Key**=**queryParams.ElementAt[1].Value**...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___
## AddApiSource (String, String, String, Bool)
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

## AddApiSource (String, String, String, String[], Bool)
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

## AddApiSource (String, String, String, Dictionary<string,string>, Bool)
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
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the Dictionary
<br/> *Configuration URL*/?**queryParams.ElementAt[0].Key**=**queryParams.ElementAt[0].Value**&**queryParams.ElementAt[1].Key**=**queryParams.ElementAt[1].Value**...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___
## AddApiSource (String, String, String, String, Bool)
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
<br/><br/>**jbAuthVar** String
<br/>Name of the Environment Variable containing the JwtBearer Authority URL.
<br/><br/>**jbClientIdVar** String
<br/>Name of the Environment Variable containing the JwtBearer client id.
<br/><br/>**jbClientSecretVar** String
<br/>Name of the Environment Variable containing the JwtBearer client secret.
<br/><br/>**jbClientScopeVar** String
<br/>Name of the Environment Variable containing the JwtBearer client scope.
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (String, String, String, String, String, String[], Bool)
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
<br/><br/>**jbAuthVar** String
<br/>Name of the Environment Variable containing the JwtBearer Authority URL.
<br/><br/>**jbClientIdVar** String
<br/>Name of the Environment Variable containing the JwtBearer client id.
<br/><br/>**jbClientSecretVar** String
<br/>Name of the Environment Variable containing the JwtBearer client secret.
<br/><br/>**jbClientScopeVar** String
<br/>Name of the Environment Variable containing the JwtBearer client scope.
<br/><br/>**routeParams** String[]
<br/>Route parameter strings will be added to the Configuration URL when calling the API. Route Parameters will be added in the order that they appear in the array.
<br/> *Configuration URL*/**routeParams[0]**/**routeParams[1]**/...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (String, String, String, String, String, Dictionary<string,string>, Bool)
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
<br/><br/>**jbAuthVar** String
<br/>Name of the Environment Variable containing the JwtBearer Authority URL.
<br/><br/>**jbClientIdVar** String
<br/>Name of the Environment Variable containing the JwtBearer client id.
<br/><br/>**jbClientSecretVar** String
<br/>Name of the Environment Variable containing the JwtBearer client secret.
<br/><br/>**jbClientScopeVar** String
<br/>Name of the Environment Variable containing the JwtBearer client scope.
<br/><br/>**queryParams** Dictionary<string,string>
<br/>Query parameter strings will be added to the Configuration URL when calling the API. Query Parameters will be added in the order that they appear in the Dictionary
<br/> *Configuration URL*/?**queryParams.ElementAt[0].Key**=**queryParams.ElementAt[0].Value**&**queryParams.ElementAt[1].Key**=**queryParams.ElementAt[1].Value**...
<br/><br/>**optional** Boolean
<br/>Whether the configuration source is optional. Default value is **false**
___

## AddApiSource (IConfiguration, Boolean)
**Authentication Types:** All types
**Filter Type:** Route Parameters or Query String Parameters\

<br/> Does not require host Environment Variables
<br/> Accepts IConfiguration which may be built using other configuration providers. This '*pre-config*' is passed into the AddApiSource method when building the *final* config.\

```C#
public static IConfigurationBuilder AddApiSource(IConfiguration config, bool optional=false)
```
### Parameters
**config** IConfiguration\
IConfiguration built from other configuration providers.\
Configuration Section **ConfigOptions:ApiSource** is required and allows configuration of all options.\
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
      "AuthSecret": null,
      "Authority": "https://demo.identityserver.io",
      "Clientid": "m2m.short",
      "ClientSecret": "secret",
      "ClientScope": "api",
      "ConfigUrlKey": null,
      "ConfigUrl": "https://localhost:5009/iapi/ConfigSettings/",
      "QueryParams": {
        "AppId": "testhost",
        "IdList": "1,3,5"
      },
      "RouteParams": []
    }
  }
}
```
#### *'Pre-Config'* Settings Descriptions\
<br/> **authType** String - Client authentication method.\ 
Acceptable Values: Anon, Windows, Certificate, ApiKey, JwtBearer\ 
<br/><br/>**authSecret** String
<br/>This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication.
<br/>When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store.
<br/>**routeParams** String[]
<br/>Route parameter strings will be added to the Configuration URL when calling the API. Route Parameters will be added in the order that they appear in the array 

### Refer to the [Samples](https://github.com/Tricklebyte/ConfigCore/wiki/Samples) page for example Clients, APIs, and fully configured Solutions.

