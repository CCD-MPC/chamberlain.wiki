[TODO] -- intro of some kind

## Local Backends

### Python3+

For small local computations or if a Spark cluster is unavailable, Conclave will generate simple Python code to 
compute local jobs.

### PySpark

When a Spark cluster is available, Conclave is able to generate efficient PySpark code for local jobs.

## MPC Backends

### Obliv-C

[Obliv-C](https://github.com/samee/obliv-c) is GCC wrapper that implements 
[Yao's Garbled Circuit Protocol](https://en.wikipedia.org/wiki/Garbled_circuit).  Obliv-C makes writing MPC workflows
 for two-party MPC very simple for developers familiar with C.

### JIFF

[JIFF](https://github.com/multiparty/jiff) is a Client/Server Javascript library for building MPC applications. 
In C2D, a Jiff server is automatically created for each computation on an OpenShift project chosen by the data 
contributors.