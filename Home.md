### [PROJECT TITLE]

This project aims to provide OpenShift projects with a simple interface to perform secure multiparty computation
 [(MPC)](https://en.wikipedia.org/wiki/Secure_multi-party_computation) over information stored on 
 [Dataverse](https://dataverse.org/). Analysts can compute aggregate statistics from private datasets without 
 any private data leaving the OpenShift project or cluster that the data is computed upon, and data holders are
  free to choose specific policy constraints that govern exactly what kind of computations may be performed.

At it's core, [PROJECT TITLE] is an implementation of [Conclave](https://github.com/multiparty/conclave), 
a query compiler for relational MPC workflows. Conclave automatically transforms SQL-like queries into a series 
of local and secure computations such that as little secure computation is done as possible. In doing so, 
Conclave is able to, in many cases, scale to realistically-sized datasets while still delivering the security
 guarantees of MPC.

Navigate this wiki:

1. [[Installation]]
2. [[Definitions]]
3. Protocol Overview
    - [[Queries]]
    - [[Workflows]]
4. Architecture
    - [[Overview]]
    - [[Backends]]
5. [[Contributing]]


