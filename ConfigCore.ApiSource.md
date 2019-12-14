# ConfigCore.ApiSource
Implements Microsoft.Extensions.Configuration.IConfigurationSource

## IConfigurationBuilder.AddApiSource Extension Method
Adds the API Source to the configuration builder source chain prior to configuration build.
 
 ### AddApiSource Overloads
Overload for single Environment Variable name parameter - 
``` 
AddApiSource(string configUrlVar,  bool optional = false)
```

 #### Parameters
| Parameter   | Type | Description | Default Value | Required |
| ----------- | ---- | ----------- | ------------- | -------- |
| configUrlVar | string | Name of Environment Variable containing the URL of the configuration API. •	The Configuration API URL value configured in the client must include the full base address and method route without parameters. (http://localhost:5000/ConfigSettings)  | NA | true|
| optional | bool | throw error | false | false |
* Required Parameter configUrlVar is the name of the Environment Variable .
* Non-required parameter optional indicates if this configuration source is optional, default is false.
* This method is the simplest and easiest to use because it only requires a single parameter for the Environment variable name containing the URL of the Configuration API. It may be used prior to any other configuration being built. 
* Because this method relies on a single input, only default settings are supported. Default AppId is the Assembly Name, Default Authentication type is Client Certificate.
* See sample project ApiConfigClient_ProgramDefault for usage example.


```  
AddApiSource(string, string, bool)  
```
Overload for Evironment Variable name parameter and application Id parameter
* One additional parameter for the application name to retreive settings for.
* Used to supply a non-default application Id as a search parameter to the API.
* Used when the Application Id is not equal to the Assembly Name.
* Client Certificate authentication will be used by default.
 
```
AddApiSource(IConfiguration,bool)
```
* AddApiSource(IConfiguration config, bool optional = false)
* Required Parameter IConfiguration. This Configuration object must contain section ConfigOptions:ApiSource. Use this method to override all default settings without the use of any Environment Variables. Specify a non-default applicationId and select non-default authentication methods and settings for APIKey Authorization or Windows Integrated Authentication. 
* This method requires that an initial Configuration object be built prior to calling the AddApiSource extension method.
** When loading configuration in Program.cs use an initial configuration builder prior to calling AddDbSource. See sample project ApiConfigClient_ProgramCustom for usage example.
** When building configuration in Startup.cs, use the default system configuration passed into the Startup class via Dependency Injection and build the final configuration in Startup.ConfigureServices. See sample project ApiConfigClient_Startup for usage example

#### Configuration Section ConfigOptions:ApiSource
``` 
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
### Api Source Options Table

| Setting | Description | Default Value |
| ------- | ----------- | ------------- |
| ConfigApiUrl | URL of the configuration API.  The URL must consist of the Base Address and method route path without parameter values.| NA |
| ConfigApiUrlKey | Name of configuration setting key where the URL of the Confiugration API is located. Override this setting if your URL value is already present in a different, non-default setting key.| ConfigOptions:ApiSource:ConfigApiUrl |

