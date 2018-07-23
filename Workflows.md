[NOTE - this is subject to change as we modify our implementation of Conclave to make it more user-friendly]

Workflows specify the input datasets and the operations to be performed on them. Immediately below is a basic 
example of a workflow with two datasets owned by parties 1 & 2, respectively. A more detailed explanation of each 
step follows further down the page.

```python
# import conclave and library functions
import conclave.lang as cc
from conclave.utils import *
from conclave import workflow


def protocol():

    # step one: define input relations
    dataset_one = [
        defCol('SSN', 'INTEGER', [1]),
        defCol('Zip_Code', 'INTEGER', [1])
    ]

    dataset_two = [
        defCol('SSN', 'INTEGER', [2]),
        defCol('Income', 'INTEGER', [2])
    ]
    
    # step two: convert input relations to Create nodes
    in1 = cc.create("in1", dataset_one, {1})
    in2 = cc.create("in2", dataset_two, {2})
    
    
    # step 3: define operations over data
    join1 = cc.join(in1, in2, 'join1', ['a'], ['a'])
    
    # step 4: reveal result to a party and return root nodes of the DAG
    out = cc.collect(join1, 2)
    
    return {in1, in2}
    
if __name__ == "__main__":

    # step 5: pass the protocol to workflow.run()
    workflow.run(protocol)
```

### Step 1: define input relations

In this step, we specify the following metadata about each dataset:

    1. Number of columns, which is equal to the number of columns defined in the list.
    2. The name of each column.
    3. The datatype for each column.
    4. The (integer) ID of the party who owns the data. The particular ID is unimportant, so long as all data owned 
    by the same organization possesses the same ID, and that all data with different owners doesn't have the same ID. 
    A convention is to just use the numbers `1, ..., n` with `n` equal to the number of unique data holders.


### Step 2: convert input relations to Create nodes

This step converts the metadata defined in step 1 into root nodes for the DAG that Conclave will use to represent 
and modify the workflow. Every workflow written in Conclave's query language must begin with a call to `create()` 
for each dataset in the computation.

### Step 3: define operations over data

This step specifies one or more transformations to be executed over the input datasets.

### Step 4: reveal result to a party and return root nodes of the DAG

Here, the variable which stores the output of the computation (`join1`, in this case) is passed to `collect()`, which
will indicate to Conclave which state of the processed data should be outputted, and which party that output should be
revealed to. After collecting the output data, the root nodes of the DAG should be returned by the protocol so that 
Conclave can process the DAG and dispatch generate jobs for the workflow.

### Step 5: pass the protocol to workflow.run()

Once the protocol has been written, it is passed to the `workflow.run()` function. This function packages all of 
Conclave's functionality and dispatches the computation.














