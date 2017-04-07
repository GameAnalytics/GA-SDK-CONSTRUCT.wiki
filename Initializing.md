Call this action to initialize the SDK:  

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_construct/initialize.png)

Remember to  set the **game key** and **secret key** for your game in **Properties** section on the **GameAnalytics** object:

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_construct/ga_properties.png)

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

&nbsp;

Below is a common example of the code placed in a script lets call it **main.js**.

``` javascript
function onStart(){
    // ... other code from your project ...

    ga.GameAnalytics.setEnabledInfoLog(true);
    ga.GameAnalytics.setEnabledVerboseLog(true);

    ga.GameAnalytics.configureBuild("0.10");

    ga.GameAnalytics.configureAvailableResourceCurrencies(["gems", "gold"]);
    ga.GameAnalytics.configureAvailableResourceItemTypes(["boost", "gold"]);
    ga.GameAnalytics.configureAvailableCustomDimensions01(["ninja", "samurai"]);
    ga.GameAnalytics.configureAvailableCustomDimensions02(["whale", "dolphin"]);
    ga.GameAnalytics.configureAvailableCustomDimensions03(["horde", "alliance"]);

    ga.GameAnalytics.initialize([game key]", "[secret key]);
};
```

&nbsp;

[**NEXT &nbsp;→**](About-Events)