
for doing the non deterministic failure prone logics we use the unit called the activity 

```python
from temporalio import activity

@activity.defn
async def greet_in_french(name: str) -> str:
    return f"Bonjour {name}!"
```

Activities have the same rules about types allowed as input parameters and return values as the Workflow Definition. For example, anything that converts to JSON is fine, but things like `datetime`, functions, or other non-serializable data types are not. Temporal doesn't impose rules about how this function is named. Temporal recommends you keep your Workflow Definitions in a separate file from the rest of your code. Due to the Temporal Python SDK implementation the Workflow Definition file is reloaded on every execution. Minimizing the contents of that file will minimize reloads and improve performance.

Here the temporal worker need to be non blocking bcz it handle reply multiple activities and network calls with the server so the activities need to be non blocking 

so we design the activities using 
1. Async by asyncio
2. Sync using concurrent.futures.ThreadPoolExecutor
3. Sync using concurrent.futures.ProcessPoolExecutor


consider the async safe functionalities usage otherwise they will lead to some unwanted  issues in the event loop. actually the sync activities executed through the ThreadPoolExecutor or ProcessPoolExecutor so  confirm the async support of the functionalities  can increase teh efficiency.

Activities also need to be registered in the workers

NOTE : When we register them we need to give the correct executor for them actually 
process pool executor or thread pool executor needed there !!!



EXECUTING THE ACTIVITIES 

Actually the activities can executed inside the workflow 

```python
from datetime import timedelta
from temporalio import workflow

# Import activity, passing it through the sandbox without reloading the module
with workflow.unsafe.imports_passed_through():
    from translate import TranslateActivities


@workflow.defn
class GreetSomeone:
    @workflow.run
    async def run(self, name: str) -> str:
        greeting = await workflow.execute_activity_method(
            TranslateActivities.greet_in_spanish,
            name,
            start_to_close_timeout=timedelta(seconds=5),
        )

        farewell = await workflow.execute_activity_method(
            TranslateActivities.farewell_in_spanish,
            name,
            start_to_close_timeout=timedelta(seconds=5),
        )

        return f"{greeting}\n{farewell}"
```




