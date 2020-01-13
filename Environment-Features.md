# IHostEnvironmentExtensions Class
<br/>Namespace: **ConfigCore.Extensions**
<br/>Assembly:  **ConfigCore.Dll**
<br/><br/>**Extension methods for IHostEnvironment** check for environments, **QA**, **Local**, and **Test**.

## IsLocal(IHostEnvironment)
Checks if the current host Environment name is "Local"

```C#
public static bool IsLocal(this IHostEnvironment hostEnvironment)
```
### Parameters
**hostEnvironment** IHostEnvironment
<br/>   An instance of IHostEnvironment 
### Returns
**Boolean**
___
## IsTest(IHostEnvironment)
Checks if the current host Environment name is "Test"

```C#
public static bool IsTest(this IHostEnvironment hostEnvironment)
```
### Parameters
**hostEnvironment** IHostEnvironment
<br/>   An instance of IHostEnvironment 
### Returns
**Boolean**
___
## IsQA(IHostEnvironment)
Checks if the current host Environment name is "QA"

```C#
public static bool IsQA(this IHostEnvironment hostEnvironment)
```
### Parameters
**hostEnvironment** IHostEnvironment
<br/>   An instance of IHostEnvironment 
### Returns
**Boolean**