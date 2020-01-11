# IHostingEnvironmentExtensions Class
<br/>Namespace: **ConfigCore.Extensions**
<br/>Assembly:  **ConfigCore.Dll**
<br/><br/>**Extension methods for IHostEnvironment**

## IsLocal(IHostingEnvironment)
Checks if the current host Environment name is "Local"

```C#
public static bool IsLocal(this IHostingEnvironment hostingEnvironment)
```
### Parameters
**hostingEnvironment** String
<br/>   An instance of IHostingEnvironment 
### Returns
**Boolean**
___
## IsLocal(IHostingEnvironment)
Checks if the current host Environment name is "QA"

```C#
public static bool IsQA(this IHostingEnvironment hostingEnvironment)
```
### Parameters
**configUrlVar** String
<br/>   Name of Environment Variable containing the URL of the configuration API, must include the full base address and method route without parameters. 
### Returns
**Boolean**