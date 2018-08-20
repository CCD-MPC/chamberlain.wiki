[TODO] -- intro of some kind

## Local Backends

### Python3+

For small local computations or if a Spark cluster is unavailable, Conclave will generate simple Python code to 
compute local jobs.

### PySpark

When a Spark cluster is available, Conclave is able to generate efficient PySpark code for local jobs.


## MPC Backends

### Obliv-C

[Obliv-C](https://github.com/samee/obliv-c) is GCC wrapper that implements Yao's Garbled Circuit Protocol [TODO -- CITATION]. 
Obliv-C makes writing MPC workflows for two-party MPC very simple for developers familiar with C. Conclave is 
currently limited to Obliv-C for MPC computations.

### Future Work: JIFF

JIFF (JavaScript Implementation of Federated Functionalities) [TODO -- citation and verify acronym]