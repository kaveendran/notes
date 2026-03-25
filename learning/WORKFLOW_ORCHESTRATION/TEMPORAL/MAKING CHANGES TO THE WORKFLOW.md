# Input Parameters and Return Values

In general, you should avoid changing the number or types of input parameters and return values for your Workflow.

Temporal recommends that your Workflow Function takes a single input parameter, a `dataclass`, rather than multiple input parameters. Adding optional fields to the dataclass doesn't change the type of the dataclass itself, so this provides a backwards-compatible way to evolve your code. Note that the examples used in this course don't follow this advice, which was a deliberate choice meant to reduce complexity and make it easier for Python beginners to follow along. However, you'll see this pattern in the Temporal tutorials written in Python.

or else the new worker deployment will clash the old history replay 

# Determinism

In Temporal, **determinism** is the golden rule. It means that if the Workflow code is replayed with the same inputs and the same history of events, it **must** take the exact same execution path every time.

### Why does this matter?

Temporal achieves fault tolerance through **Replaying**. If the worker running your workflow crashes, a new worker takes over. It downloads the "History" (the list of things that already happened) and re-runs your code from the beginning to rebuild its state.

If your code behaves differently during this replay than it did the first time, the "History" won't match the "Code," and you get a **Non-Determinism Error**, which breaks your workflow.
to handle the non determinism we have the unit called activities 

this replay and the determinism maintained bcz of  we need to maintain the data integrity 


(important)
# Versioning

Since Workflow Executions in Temporal can run for long periods — sometimes months or even years — it's common to need major changes to a Workflow Definition, even while a particular Workflow Execution is in progress. For example, imagine that your Workflow currently notifies a customer when an order is shipped with an e-mail notification. Later, you decide to change the Workflow so that it sends both an email and a text message instead. Versioning is a feature in Temporal that helps manage these code changes safely. With Versioning, you can modify your Workflow Definition so that new executions use the updated code, while existing ones continue running the original version. This is particularly useful when you make a non-deterministic change — one that leads to a change in the order of execution within a running Workflow Execution. Temporal's SDK allows you to track and manage these versions, letting older executions use the original code while new executions use the modified version. You can use the SDK’s ["Versioning"](https://docs.temporal.io/develop/python/versioning) feature to identify when a non-deterministic change is introduced.

Learn more about Versioning in our free [Versioning Workflows](https://learn.temporal.io/courses/versioning/) course.

|**Everything Inside the Workflow**|**Everything Outside (Activities)**|
|---|---|
|**"The Brain"**|**"The Hands"**|
|Decision making (`if/else`)|Talking to Databases|
|Loops and sequences|Sending Emails / SMS|
|Waiting for time (`workflow.sleep`)|Calling External APIs|
|Keeping track of variables|Heavy Image/Video Processing|
|**Must be Deterministic** (No randomness)|**Can be Messy** (Can fail, can be random)|