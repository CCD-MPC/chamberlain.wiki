A User dispatches computations by submitting a **workflow** to Conclave-Web. A high-level summary of the protocol 
execution is detailed below.

[[/images/ConclaveArchitecture.png]]

### 1. User submits workflow.

Conclave jobs are dispatched via Conclave-Web. A user simply identifies the Swift endpoints for the data that they would like to compute over, uploads a protocol, and hits Compute. Then, a Conclave Pod will be launched in the appropriate OpenShift project for each dataset in the computation. These pods will communicate throughout the process, and a single compute party will write output data back to Swift when the protocol completes.

[TODO] -- determine a sensible way to map selected datasets to input relations in workflow.
        
        - If we autopopulate the column definitions and calls to create(), then we'll have to assume that the 
        user knows the name that will be given to the variable that stores each Create node, as well as the names
        of the columns in it's corresponding dataset. 
        
        - On the other hand, if we leave the defCol() and create() calls to the user, then we'll need to be able
        to map each input dataset to each list of defCol() functions (that list defines a dataset). 
        
        - Note than in either scenario, the user will be assumed to know the names of every column for each 
        dataset.
        
### 2. Workflow is verified by each organization's policy engine.

[TODO] - detail exactly how policy engine works after we build it.

Every participating OpenShift project is assumed to have supplied a policy detailing exactly which kind of 
workflows they will allow over their data. Once a workflow is submitted to Conclave-Web, it is verified by each 
OpenShift project's policy engine before it is dispatched. If a workflow is rejected, the job is aborted and the
user is notified.

### 3. If both policy engines approve, a Conclave Pod (CC) is spawned on each organization's OpenShift project.

Within each Conclave Pod, the submitted workflow will be decomposed into a series of local and MPC computations,
which will then be executed in the appropriate order. As communication is necessary for MPC jobs, a communication
channel must be established between each pair of Pods.

[TODO] - introduce containerized jobs with some explanation of microservices architecture or something like that

Each sub-computation will be dispatched as a Job running on a containerized backend. Thus, each organization will
be provided with images for Python3.6, PySpark, and Obliv-C (more to come as Conclave adopts additional backends).

__Note on permissions__ -- Conclave-Web is only able to launch Pods on an organization's OpenShift project via 
Service Accounts. Therefore, each organization is expected to provide Conclave-Web with a Service Account token 
that can be used to launch Conclave Pods on their project. Note also that the permissions granted by this token 
will be conditional on approval by the organization's policy engine. 

### 4. Intermediate data is read & written from each organization's Swift volume.

Intermediate data for sub-computations will be read from and written to a Swift volume controlled by the 
corresponding data holder. Read operations must first be written to the container performing the computation,
and write operations will be written to the same Swift volume that the orginal data was read from. All intermediate
data is destroyed by the Conclave Pod when the computation terminates.

### 5.  When the computation is finished, output is written to a Swift volume that the User can access.

The User is assumed to have provided Conclave-Web with a Swift endpoint where the output data can be accessed.
When the computation terminates, the output data is written to this endpoint and the User retrieves the written
data.
 