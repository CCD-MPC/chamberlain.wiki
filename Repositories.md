This section will briefly explain each repository in the CCD system.

#### [chamberlain](https://github.com/CCD-MPC/chamberlain)

Chamberlain acts as a web-server and orchestrator for CCD jobs. When a job is submitted via the `submit` API,
a set of conclave pods are dynamically configured and dispatched to the appropriate namespaces. This repository also
provides installation utilities for client and server CCD setups.


#### [conclave](https://github.com/multiparty/conclave)

Conclave is a relational query compliler for MPC. The purpose of CCD is to provide the functionality of conclave on 
the MOC as a service.
Using a hybrid approach to MPC, Conclave implements several MPC backends ([JIFF](https://github.com/multiparty/jiff), 
[OblivC](https://github.com/samee/obliv-c), and [Sharemind](https://sharemind.cyber.ee/)), and Python and Apache Spark
for local processing.


#### [dogma](https://github.com/CCD-MPC/dogma)

Dogma provides a simple policy language that allows users to exercise control over which kinds of workflows they would 
like to be performed over their data. More information on how policies are constructed and evaluated in available in the
README of the repository.


#### [catechism](https://github.com/CCD-MPC/catechism)

Catechism stores all Dockerfiles related to CCD deployment.

#### [curia](https://github.com/CCD-MPC/curia)

Curia houses all utilities for handling data to and from remote object stores (Swift and Dataverse).