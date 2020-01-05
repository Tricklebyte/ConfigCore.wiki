# IConfigurationBuilder.AddApiSource Extension Methods

 ## AddApiSource (IConfigurationBuilder, String)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 
<br/><br/> **Authentication:** Windows, Anonymous 
<br/> Uses default values for **appId** (*assembly name*) and **optional** (*false*)


```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string urlKeyVar)
```
### Parameters
| **Parameter**   | **Type** | **Description** | **Valid Values**  
| ----------- | ---- | -------------------- | ------------- | 
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/) 
<br/>


 ## AddApiSource (IConfigurationBuilder, String, Boolean)
Adds the ApiClient configuration source to the builder 
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 
<br/> **Authentication:** Windows, Anonymous 
<br/> **Optional parameter**
<br/> Uses default value for **appId** (*assembly name*)

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string urlKeyVar, bool optional)
```

 | **Parameter**   | **Type** | **Description** | **Valid Values** | 
 | ----------- | ---- | -------------------- | ------------- | 
 | configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/)  | 
 | Optional | bool | Indicates if this configuration source is optional. When set to false, an exception will be thrown if the APISource fails to connect to the API.  | true, false | 

<br/>
 ## AddApiSource (IConfigurationBuilder, String, String)
Adds the ApiClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 
<br/><br/> **Authentication:** Certificate, ApiKey 
<br/> Uses default values for **appId** (*assembly name*) and **optional** (*false*)

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string authType, string authSecretVar)
```

 #### Parameters
| **Parameter**   | **Type** | **Description** | **Valid Values** | 
| ----------- | ---- | -------------------- | ------------- | 
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/)  | NA | true |
| authType | string | Client authentication method | ApiKey, Certificate |
| authSecretVar | string | Name of Environment Variable containing the authentication secret. This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication | When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store. | 

<br/>
 ## AddApiSource (String, String, Boolean)
 Override for Certificate or ApiKey Authentication using custom application id. May be used when initializing the Host before any other configuration or services have been loaded. Requires the presence of one Environment Variable on the Client to provide the URL of the Configuration API. 

```C#
public static IConfigurationBuilder AddApiSource(this IConfigurationBuilder builder, string urlKeyVar, string appId, bool optional)
```

 #### Parameters
| **Parameter**   | **Type** | **Description** | **Valid Values** | **Default Value** | **Required** |
| ----------- | ---- | -------------------- | ------------- | -------- | ---------- | 
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/)  | NA | true |
| authType | string | Client authentication method | Anon, ApiKey, Certificate, Windows | Windows | false |
| authSecretVar | string | Name of Environment Variable containing the authentication secret. This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication | When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store. | NA | Required when using Certificate or API Key Authentication only. |
| AppId | string | Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId. | any string | Client assembly name | false |
| Optional | bool | Indicates if this configuration source is optional. When set to false, an exception will be thrown if the APISource fails to connect to the API.  | true, false | false | false |

<br/>
 ## AddApiSource (String, String, String)
 Override for Certificate or ApiKey Authentication using Default AppId. May be used when initializing the Host before any other configuration or services have been loaded. Requires the presence of one Environment Variable on the Client to provide the URL of the Configuration API. 

```C#
AddApiSource(string configUrlVar, string authType = null,string authSecretVar = null, string appId=null, bool optional = false)
```

 #### Parameters
| **Parameter**   | **Type** | **Description** | **Valid Values** | **Default Value** | **Required** |
| ----------- | ---- | -------------------- | ------------- | -------- | ---------- | 
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/)  | NA | true |
| authType | string | Client authentication method | Anon, ApiKey, Certificate, Windows | Windows | false |
| authSecretVar | string | Name of Environment Variable containing the authentication secret. This will be the thumbprint when using Certificate Authentication, or the API Key when using APIKey Authentication | When using Certificate Authentication, the thumbprint must match a locally installed Certificate in the Personal store. | NA | Required when using Certificate or API Key Authentication only. |
| AppId | string | Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId. | any string | Client assembly name | false |
| Optional | bool | Indicates if this configuration source is optional. When set to false, an exception will be thrown if the APISource fails to connect to the API.  | true, false | false | false |



<br/>
## AddApiSource(Iconfiguration,[bool])
Overload with parameter for IConfiguration object.
This method accepts an IConfiguration Object which must be built prior to calling AddApiSource.
Use this method to obtain values for the URL and Authentication Secret using other configuration sources.
Configuration Section **ConfigOptions:ApiSource** provides the values required to connect, authenticate, and retrieve settings from the Configuration API.


```c#
AddApiSource(IConfiguration config,bool optional = false)
```

* Required Parameter IConfiguration. This Configuration object must contain section ConfigOptions:ApiSource. 
* This method requires that an initial Configuration object be built prior to calling the AddApiSource extension method.
* When using Program.cs for configuration, use an initial configuration builder prior to calling AddApiSource. See sample project [ApiConfigClient_ProgramCustom](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/ConfigClient_ApiCustom) for usage example.
* When building configuration in Startup.cs, use the default system configuration passed into the Startup class via Dependency Injection and build the final configuration in Startup.ConfigureServices. See sample project [ApiConfigClient_Startup](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/Clients/ConfigClient_ApiStartup) for usage example

### Configuration Section ConfigOptions:ApiSource
```json 
"ConfigOptions": {
    "ApiSource": {
      "AuthType": null,
      "AuthClaimType": null,
      "AuthClaimValue": null,
      "ConfigApiUrlKey": null,
      "ConfigApiUrl": "https://localhost:44397/iapi/ConfigSettings/",
      "AppId": null
    }
}
```
### Api Source Options 
| **Name** | **Description** | **Valid Values** | **Default Value** |
|   ------ | --------------------------- | --------------- | ---------------- |
| ConfigApiUrl | The URL of the configuration API | Base Address and method route path without parameters | NA |
| ConfigApiUrlKey | Name of configuration setting key where the URL of the Configuration API is located. Override this setting if your URL value is already present in a different, non-default setting key.| The name of any setting found in the IConfiguration object parameter | ConfigOptions:ApiSource:ConfigApiUrl |
| AuthType | Selected Authentication type for the HTTP client | ApiKey, Certificate, Windows, Anon | Windows|
| AuthValue| Value of the Certificate Thumbprint or API Key | String | NA |
 


