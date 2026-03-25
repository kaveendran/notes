A sequence of steps (in temporal workflow definition) these sequence of steps executed by running the workflow 

Example :
1. ticket booking
2. pizza ordering
3. filling a report (loan application)

workflows can contain 
* long running business logics 
* conditional statements 
* cycles (steps that refer to the previous steps)

example sequence of processes 
![[Pasted image 20260118200048.png]]



# Values Must Be Serializable

Temporal maintains information about current and past Workflow Executions. One benefit of this is that you can use the Web UI to explore these details when investigating a problem, even one that may have occurred several days earlier. However, this also affects how you design Workflow Definitions.

In order for Temporal to store the Workflow's input and output, data used in input parameters and return values must be serializable. By default, Temporal can handle null or binary values, as well as any data that can be serialized into JSON. This means that most of the types you'd typically use in a function, such as integers and floating point numbers, boolean values, and strings, are all handled automatically, as are [`dataclasses`](https://docs.python.org/3/library/dataclasses.html) composed from these types, but types such as `datetime`, functions, or other non-serializable data types are prohibited as either input parameters or return values.


# Avoid Passing Large Amounts of Data

Because the Event History contains the input and output, which is also sent across the network from the application to the Temporal Cluster, you'll have better performance if you limit the amount of data sent. For example, imagine you've created a Workflow that will convert audio files from one format to another. It would be much better to pass the path or URL for the files as input than to pass the _content_ of the files.

To protect against unexpected failures caused by sending or storing too much data, the Temporal Server imposes various limits beyond which it will emit warnings or errors, depending on the severity. The documentation includes a page that [details these limits](https://docs.temporal.io/kb/temporal-platform-limits-sheet).


in the workflows the data is fetched from the temporal server it self so the data should be small if its really larger cant handle that by the temporal network calls so when design the systems need to think about this !!


workflow execution can be done by client or cli  for development procedures using the cli is a good approach actually after when we trigger the workflow it will submitted to the  cluster of services and retruns a  id back 
```
$ temporal workflow start \
    --type GreetSomeone \
    --task-queue greeting-tasks \
    --workflow-id my-first-workflow \
    --input '"Mason"'
```


using the sdk client 
```python
import asyncio
import sys

from greeting import GreetSomeone
from temporalio.client import Client


async def main():
    # Create client connected to server at the given address
    client = await Client.connect("localhost:7233")

    # Execute a workflow # execute workflow also can be done here 
    handle = await client.start_workflow(
        GreetSomeone.run,
        sys.argv[1],
        id="greeting-workflow",
        task_queue="greeting-tasks",
    )

    print(f"Started workflow. Workflow ID: {handle.id}, RunID {handle.result_run_id}")

    result = await handle.result()

    print(f"Result: {result}")


if __name__ == "__main__":
    asyncio.run(main())
```


How to view workflow history 
in cli 

```
$ temporal workflow show --workflow-id my-first-workflow
```

NAMESPACES 

logical separation for the workflows  this will isolate the same server for multiple specific runs 
