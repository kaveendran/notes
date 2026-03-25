
Temporal Architecture

![[Pasted image 20260118200353.png]]
Temporal server could accessed by this things 
1. Temporal's command-line interface (CLI)
2. Temporal's web-based user interface (Web UI)
3. A Temporal Client embedded into the applications you run(developer end)

This is how the own app and temporal services interconnected using grpc protocol
![[Pasted image 20260118200259.png]]


Workers

temporal cluster of services don't execute the code by them self the cluster ensure the durable execution done that through the orchestration  the execution done by the workers the workers communicate with the temporal server and do the execution of the code.

![[Pasted image 20260118201004.png]]


The application will contain the code used to initialize the Worker, the Workflow and other functions that comprise your business logic, and possibly also code used to start or check the status of the Workflow. At runtime, you'll need everything needed to execute the application, which will include any libraries or other dependencies referenced in your code, on each machine where at least one Worker process will run. Temporal uses gRPC for communication, so each machine running a Worker will require connectivity to the frontend service on the Temporal cluster.

## Worker Connectivity

Since the Worker uses a Temporal Client to communicate with the Temporal Cluster, each machine running a Worker will require connectivity to the Cluster’s Frontend Service, which listens on TCP port 7233 by default.