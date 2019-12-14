ConfigCore.ApiSource
Implements Microsoft.Extensions.Configuration.IConfigurationSource

# IConfigurationBuilder.AddApiSource Extension Method
Adds the ConfigCore.APISource to the configuration builder source chain prior to configuration build.
The ConfigCore.ApiSource also initializes the ConfigCore.ApiProvider which does the actual work of calling the API and adding the configuration settings during the build process.

 # AddApiSource Overloads
## Overload with parameter for IConfiguration object
This method accepts an IConfiguration Object that must contain configuration Section ConfigOptions:ApiSource. Use this overload when you need to override any of the default settings used by the ApiProvider for API communication, authentication, and result filtering. See default option values in table below

```c#
AddApiSource(IConfiguration config,bool optional = false)
```

* Required Parameter IConfiguration. This Configuration object must contain section ConfigOptions:ApiSource. Use this method to override all default settings without the use of any Environment Variables. Specify a non-default applicationId and select non-default authentication methods and settings for APIKey Authorization or Windows Integrated Authentication. 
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
|   ---- | ----------- | ------------ | ------------- |

#### **Setting - ConfigApiUrl** 
* **Description** - The URL of the configuration API.  
* **Valid Values** - The URL must consist of the Base Address and method route path without parameters.(http://localhost:5000/ConfigSettings/)
* **Default Value** - NA


| ConfigApiUrlKey | Name of configuration setting key where the URL of the Configuration API is located. Override this setting if your URL value is already present in a different, non-default setting key.| ConfigOptions:ApiSource:ConfigApiUrl |
| AuthType | Selected Authentication type for the HTTP client | Certificate, Windows, ApiKey | Certificate

 ## Overload for single Environment Variable name parameter - 
* This method is the simplest and easiest to use because it only requires a single parameter for the Environment variable name containing the URL of the Configuration API. It may be used prior to any other configuration being built. 
* Because this method relies on a single input, only default settings are supported. Default AppId is the Assembly Name, Default Authentication type is Client Certificate.
* See sample project ApiConfigClient_ProgramDefault for usage example.
```C#
AddApiSource(string configUrlVar,  bool optional = false)
```

 #### Parameters
| Parameter   | Type | Description | Default Value | Required |
| ----------- | ---- | ----------- | ------------- | -------- |
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. |The Configuration API URL value must include the full base address and method route without parameters. (http://<i></i>http://localhost:5000/ConfigSettings/)  | true|
| optional | bool | Indicates if this configuration source is optional. When set to false, an exception will be thrown if the APISource fails to connect to the API or generates any other errors.  | false | false |





```c#  
AddApiSource(string, string, bool)  
```
### Overload for Evironment Variable name parameter and application Id parameter
* One additional parameter for the application name to retreive settings for.
* Used to supply a non-default application Id as a search parameter to the API.
* Used when the Application Id is not equal to the Assembly Name.
* Client Certificate authentication will be used by default.
 
