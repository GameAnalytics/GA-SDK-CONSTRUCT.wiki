Almost every piece of this code is run using a dedicated low-priority serial thread queue to avoid UI lag or sudden performance spikes.

The queue will execute each task sequentially. If the SDK add several tasks to the queue then each will be executed in turn. A task could be adding an event or submitting all queued events.

Consider this example with 3 calls.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_construct/thread_handling.png)

The queuing will make sure that each task is completely finished before proceeding to the next one.

&nbsp;

[**NEXT &nbsp;→**](There-is-more!)
