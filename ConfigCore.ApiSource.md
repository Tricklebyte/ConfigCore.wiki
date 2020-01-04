ConfigCore.ApiSource
Implements Microsoft.Extensions.Configuration.IConfigurationSource

# IConfigurationBuilder.AddApiSource Extension Method
Adds the ConfigCore.APISource to the configuration builder source chain prior to configuration build.
The ConfigCore.ApiSource also initializes the ConfigCore.ApiProvider which does the actual work of calling the API and adding the configuration settings during the build process.

 # AddApiSource Overloads

## Overload with Option Parameters- 
```C#
AddApiSource(string configUrlVar, string authType = null,string authSecretVar = null, string appId=null, bool optional = false)
```
* This method is the simplest and easiest to use because It may be called independently from Program.cs, prior to any other configuration being built. 
* When using Windows Authentication, it only requires a single parameter for the Environment variable name containing the URL of the Configuration API.


 #### Parameters
| **Parameter**   | **Type** | **Description** | **Valid Values** | **Default Value** | **Required** |
| ----------- | ---- | ----------- | ------------- | -------- | ---------- | 
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. | The Configuration API URL value must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings/)  | NA | true |
| authType | string | Client authentication method | Anon, ApiKey, Certificate, Windows | Windows | false |
| optional | bool | Indicates if this configuration source is optional. When set to false, an exception will be thrown if the APISource fails to connect to the API.  | false | false |
| authSecretVar | string | Name of Environment Variable containing the authentication secret| Thumbprint of Client Certificate or API Key value | NA | Required when using Certificate or API Key Authentication only.

### Option Parameter Examples
#### 1. Windows Authentication with default application Id
Example requires the presence of client Environment Variables "CONFIGAPI-URL" and "CONFIGAPI-AUTHSECRET"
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
* The Client Environment Variable named CONFIGAPI-URL  must contain the full path to the method action without parameter values
* AuthType parameter is not present so Windows Authentication is used by default
* AuthSecretVar parameter is not required because the Authentication type is not Certificate or APIKey
* AppId parameter is not present so the assembly name of the client will be used by default. The Application ID is used as the parameter to the API search method. The api should return settings for this client only, based on the value of AppId
* Optional parameter is not present, so this configuration source is required. An exception will be generated if the api client is unable to connect.
* See sample project ApiConfigClient_ProgramDefault for complete usage example.

#### 2. Certificate Authentication with custom application Id
Example requires the presence of client Environment Variables "CONFIGAPI-URL" and "CONFIGAPI-AUTHSECRET" 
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
* The CONFIGAPI-URL environment variable must contain the full path to the method action without parameter values
* authType parameter "Certificate" specifies Client Certificate Authentication
* authSecretVar parameter is not required because the Authentication type is not Certificate or APIKey
* 

* See sample project ApiConfigClient_ProgramDefault for complete usage example.
## Overload with parameter for IConfiguration object
This method accepts an IConfiguration Object. Use this overload when you need to override default settings used by the ApiProvider for API communication, authentication, and result filtering. 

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
 

```c#  
AddApiSource(string, string, bool)  
```
### Overload using Environment Variables name parameter and application Id parameter
* One additional parameter for the application name to retreive settings for.
* Used to supply a non-default application Id as a search parameter to the API.
* Used when the Application Id is not equal to the Assembly Name.
* Client Certificate authentication will be used by default.
 
