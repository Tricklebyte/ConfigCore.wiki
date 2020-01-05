ConfigCore.ApiSource
Implements Microsoft.Extensions.Configuration.IConfigurationSource

# IConfigurationBuilder.AddApiSource Extension Method
Adds the ConfigCore.APISource to the configuration builder source chain prior to configuration build.
The ConfigCore.ApiSource also initializes the ConfigCore.ApiProvider which does the actual work of calling the API and adding the configuration settings during the build process.

 ## AddApiSource (string, [bool]=false)
 Basic method for Anonymous and Windows Authentication using Default AppId. May be used when initializing the Host before any other configuration or services have been loaded. Requires the presence of one Environment Variable on the Client to provide the URL of the Configuration API. 

```C#
AddApiSource(string configUrlVar, bool optional = false)
```

 #### Parameters
| **Parameter**   | **Type** | **Description** | **Valid Values** | **Default Value** | **Required** |
| ----------- | ---- | -------------------- | ------------- | -------- | ---------- | 
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/)  | NA | true |
| Optional | bool | Indicates if this configuration source is optional. When set to false, an exception will be thrown if the APISource fails to connect to the API.  | true, false | false | false |


 ## AddApiSource (string, string, [bool])
 Override for Anonymous and Windows Authentication using Custom AppId. May be used when initializing the Host before any other configuration or services have been loaded. Requires the presence of one Environment Variable on the Client to provide the URL of the Configuration API. 

```C#
AddApiSource(string configUrlVar, string appId=null, bool optional = false)
```

 #### Parameters
| **Parameter**   | **Type** | **Description** | **Valid Values** | **Default Value** | **Required** |
| ----------- | ---- | -------------------- | ------------- | -------- | ---------- | 
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/)  | NA | true |
| AppId | string | Used as the search filter parameter when calling the API. The API should return settings for this client only, based on the value of AppId. | any string | Client assembly name | false |
| Optional | bool | Indicates if this configuration source is optional. When set to false, an exception will be thrown if the APISource fails to connect to the API.  | true, false | false | false |

### Override Method Examples
#### EXAMPLE 1. 

Windows / Anonymous Authentication  
Default Application Id

**Requirements:**
* Environment Variable "CONFIGAPI-URL" must be found on Client.
* The API must be configured for Windows Authentication or Anonymous access.
* When using Windows Authentication, the client must be executing as a Windows profile that can authenticate with the API Host

```C#
 public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args).ConfigureAppConfiguration(config =>
            {   
                config.AddApiSource("CONFIGAPI-URL");
            })
               .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                });
           ... 
```
**Parameters:**
* **ConfigUrlVar** parameter specifies the name of the Client Environment Variable where the URL is stored for the API. 
* **AuthType** parameter is not present so Windows Authentication is used by default.
* **AuthSecretVar** parameter is not required because the Authentication type is not Certificate or APIKey.
* **AppId** parameter is not present so the assembly name of the client will be used by default. 
* **Optional** parameter is not present, so this configuration source is required. 



 ## AddApiSource (string, [bool])
 Basic method for Anonymous and Windows Authentication using Default AppId. May be used when initializing the Host before any other configuration or services have been loaded. Requires the presence of one Environment Variable on the Client to provide the URL of the Configuration API. 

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


#### EXAMPLE 2. Windows/Anonymous Authentication With Custom Application Id
**Requirements:**
* Environment Variables "CONFIGAPI-URL" and "CONFIGAPI-AUTHSECRET must be present on Client.
* API must be configured to require Certificate Authentication
* Client Root Certificate must be trusted by Host.

```C#
 public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args).ConfigureAppConfiguration(config =>
            {   
                config.AddApiSource("CONFIGAPI-URL", "Certificate", "CONFIGAPI-AUTHSECRET","97104");
            })
               .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                });
           ...
```
* **ConfigUrlVar** parameter "CONFIGAPI-URL" specifies the name of the Client Environment Variable where the URL is stored. The Environment Variable value must be the full URL path to the API method action without parameter values.
* **authType** parameter "Certificate" specifies Client Certificate Authentication
* **authSecretVar** parameter "CONFIGAPI-AUTHSECRET" specifies the name of the Client Environment Variable where the thumbprint of the Client Certificate is stored. This parameter is required in this example because authType is set to "Certificate". A certificate must be found in the Client's Personal Certificate store that matches this thumbprint.
* **appId** parameter "97104" is set to a custom value that the API will use to select and return configuration settings for this client only. 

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
 


