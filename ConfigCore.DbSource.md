## AddDbSource (IConfigurationBuilder, String)
Adds the DbClient configuration source to the builder
<br/> May be used when initializing the Host before any other configuration or services have been loaded. 
```C#
public static IConfigurationBuilder AddDbSource(this IConfigurationBuilder builder, string connStringVar)
```

### Parameters
**connStringVar** String
<br/>   Name of Environment Variable containing the SQL Server connection string
___