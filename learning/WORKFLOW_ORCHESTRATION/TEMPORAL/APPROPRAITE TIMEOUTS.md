
**Start-to-Close** Timeout represents the time allowed for the execution of an Activity Task, so it should be set slightly longer than the maximum duration you'd expect for that Activity to complete successfully. A Start-to-Close Timeout of 5 seconds might be appropriate for an Activity in a basic Hello World example, which should return the greeting in a fraction of a second:

```python
# Start-to-Close Timeout should be set a little longer than the maximum
# length of time you expect for the Activity to complete successfully

result = await workflow.execute_activity_method(
    MyActivities.execute,
    input,
    start_to_close_timeout=timedelta(seconds=5),
)
```


The Start-to-Close Timeout should be set to slightly longer than the slowest successful execution you expect for the Activity. this is the way the temporal cluster detect the worker failure 

ACTIVITY FAILURE RETRIES 
default behaviour is to retry the failed activity again but there could be some parameters setupped for take control over this thing.

# Changing the Timing and Number of Retry Attempts

Four properties determine the timing and number of retries:

|Property|Description|Default Value|
|---|---|---|
|initial_interval|Duration before the first retry|1 second|
|backoff_coefficient|Multiplier used for subsequent retries|2.0|
|maximum_interval|Maximum duration between retries|100 * initial_interval|
|maximum_attempts|Maximum number of retry attempts before giving up|0 (unlimited)|


Retry policy 
![[Pasted image 20260118235749.png]]


