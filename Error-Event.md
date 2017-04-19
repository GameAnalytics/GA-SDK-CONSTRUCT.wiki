## Error Events

Used to track custom error events in the game. You can group the events by severity level and attach a message.

To add a custom error event call the following function:
![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_construct/error_event.png)

&nbsp;

Field         | Type     | Description    | Example
:------------ | :------- | :------------- | :-----------
severity      | enum     | Severity of error | Debug <br> Info <br> Warning <br> Error <br> Critical  
message       | string   | Error message (can be null) | "Error when entering level12"
 
&nbsp;

> :information_source:  
> For more information on the error event go [here](http://www.gameanalytics.com/docs/ga-data/).

&nbsp;

[**NEXT &nbsp;→**](Design-Event)