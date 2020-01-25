## Api GET method
The API must expose a GET method with one route string parameter for the applicationId, i.e. Client Id.

https://{Host}[:port]/{controller}/{appId}

## Results Filtering
The API will return settings for this client only, based on the value of the appId Parameter.

## Api Response
The API will return a json object array of model type [ConfigCore.Models.ConfigSetting](https://github.com/Tricklebyte/ConfigCore/blob/master/src/ConfigCore/Models/ConfigSetting.cs), filtered for one application only.
<br/> This model provides a simple key value pair to hold the SettingKey and the SettingValue

See the [API Samples](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/APIs) and [Quickstart Solutions](https://github.com/Tricklebyte/ConfigCore/tree/master/samples/QuickStarts) for fully configured api samples using multiple authentication types.