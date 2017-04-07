Call this action to initialize the SDK:  

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_construct/initialize.png)

Remember to  set the **game key** and **secret key** for your game in **Properties** section on the **GameAnalytics** object. The **initialize** action will also set the info and verbose log, manual session handling and build version based on the values set in the properties section:

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_construct/ga_properties.png?a=1)

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

&nbsp;

Below is a common example of the actions called from the **On start of layout**:

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_construct/configuration_and_initialize.png)

&nbsp;

[**NEXT &nbsp;→**](About-Events)