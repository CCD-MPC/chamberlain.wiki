This page will serve as a central source of documentation for important terms and concepts used in [PROJECT TITLE]

1. **Dataset** - Each dataset is expected to be a two-dimensional array of values & stored in .tsv or .csv format.
 A dataset is also required to store certain metadata about each column in it. 
 
    - Figure out Swift / Dataverse distinction.
    - Is each Dataverse instance specific to an OpenShift project or Cluster? Or is there a centralized Dataverse
     instance that all data will be pulled from?
    - How much metadata per dataset? So far: column names & number of columns, datatypes for each column, privacy
     constraints per column.

2. **Workflow** - A workflow is expected to be a series of SQL-like relational queries, and adhere to Conclave's 
query syntax. Allowed queries and syntax are documented at the [[Queries]] page.