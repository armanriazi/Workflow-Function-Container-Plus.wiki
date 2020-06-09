#Welcome to the Workflow-Function-Container-Plus wiki!

Modeling And Simulation Of Running Workflow In the Containers

**Pros:**
* Simulation of cost and performance
* Scalability: Container is very helpful than the virtual machines
* Elasticity: with separating logical code and data
* Decrease overhead
* Decrease start time of tasks
* Fixed data dependency
* Resource management
* Workflow Engine management

**Cons:**
* Lack of clean code and exclude of design patterns, modular
* Not using Maven and Unit Test

**Concepts:**

* Workflow: correspond with Function Composition on the simulation environment.
* Function as a Service(FaaS): Lambda or Cloud Function on the production environment.
* Cloudlet: the task of the client or job of workflow
* Serverfull: include virtual machine/on-premises
* Serverless: no server, Event-driven, Provisioning, Scalability, FaaS
* ServerMix: The proposed model included both of them. In implementing simulation we did not use FaaS or Lambda functions but we have some situations and marks of the Serverless as a kind of theoretical because we implemented with the capability of elasticity that is one of the Serverless features. on the other hand, we are going to need event-driven and arrow functions in this java program.

**Target:**
Running Montage workflow base on the container. We have two repo for implementing:
Container base on Vm:[Cloudsim-Workflow-Function-Container](https://github.com/armanriazi/cloudsim-workflow-function-container)
Container base on host:[CloudSim-Workflow-Function-Container-Plus](https://github.com/armanriazi/Workflow-Function-Container-Plus)

Container Arch
![Container](https://cdn-images-1.medium.com/max/800/1*smd8x7xJ1aGlcbs3ATrbbQ.png)

Montage workflow
![Montage-workflow](https://cdn-images-1.medium.com/max/800/1*HpB4119tw_aERjoMRyjtGQ.png)

**Part of class diagram:**
![#armanriazi](https://miro.medium.com/max/1392/1*QSosVKTZTz-XbnSTt9cGGQ.png)

**Sequential diagram of WFC architecture:**

![#armanriazi](https://miro.medium.com/max/1400/1*2Hta7uuNAGFpi-3nf6B-XA.png)

**Proposed Architecture:**

WFC has transparency and clarity on architecture and implemented java code.

![armanriazi](https://miro.medium.com/max/1400/1*vRm-lDsQSPdz65uQdJLJUg.png)

**Prerequisites:**
Resolve project libraries include: commons-math3–3.2 | 3–6.1, flanagan, jdom-2.0.0, opencsv-2.3(maybe)

**Results with montage 100:**
For executing this simulation program try to exec file: "WFCExample.java" from org.wfc.examples extension.
> #Row #JOB ID #CLOUDLET STATUS #Data CENTER ID #CONTAINER(ID SIZE) TIME #START TIME #FINISH TIME #DEPTH #COST
>  1 |- 101 STAGE-IN SUCCESS 2 101 110 0.011 0.1 0.111 0 6.433
> .
> .
> 101 |- 100 100 ,830 ,mJPEG
>  (-8.4 ,
>  7.4 ,
>  7.5 ) SUCCESS 2 100 830 0.083 7.415 7.498 9 0.449
> MinTimeBetweenEvents is 0.1
> Used MaxHeapUtilization/GB is 0.011
>  - - - - - - - - - - - - - - - - - - - - 
> The total cost is 515.31
> The total actual cpu time is 109.37
> The length cloudlets are 1079514
> The total failed counter is 0
> The total success counter is 101
> Simulation completed.

Let me know how can I help you with developing. I am eager to your suggestion
Contact me: arman2develop@gmail.com
(with topic email: WFC ...)