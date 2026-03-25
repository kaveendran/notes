worker is the code that connected with temporal cluster front end service and poll for task and execute the code 
```python
import asyncio

from temporalio.client import Client
from temporalio.worker import Worker

from greeting import GreetSomeone


async def main():
	# init the client connection
    client = await Client.connect("localhost:7233", namespace="default")
    # Run the worker
    worker = Worker(client, task_queue="greeting-tasks", workflows=[GreetSomeone])
    await worker.run()


if __name__ == "__main__":
    asyncio.run(main())
```

after the worker intialization it will go for a long poll so it will look into the queue and grab the tasks and complete them  the worker can run for long hours and times even though the worker down for sometime other workers or when the worker become online can do the work where it left actually 

