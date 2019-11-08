## Current Issues

This page documents current limitations of the CCD system and known bugs.

### Cross-project communication

The CCD system is currently configured to (in theory) be able to launch pods in different namespaces (corresponding to
the owners of the input data), which would then communicate in order to execute the workflow. CCD resolves which 
namespaces to target for a given workflow by a DB lookup by chamberlain. However, the Openshift cluster that we've 
been working with does not allow cross-project communication between pods due to incompatibility with various plugins
that are installed on it (as far as I understand). This means that all end-to-end testing of workflows that has been
done have been within a single Openshift project.
Once the cluster is capable of cross-project communication, though, this feature of the system should work 
automatically (provided that you have populated the DB storing dataset to namespace mappings correctly).

### Persistent Volumes

The SQLite DB that gets mounted on chamberlain for dataset-to-namespace lookups is stored in a Persistent Volume if 
the `redeploy_server.sh` script is run with the `--vol` argument set to True. The Openshift cluster that we've been 
working with, however, has trouble launching PV's due to an unresolved issue. This is currently dealt with by storing 
the SQLite DB in an emptyDir volume that gets mounted on the pod. If the pod is redeployed, then the emptyDir volume
is destroyed along with the DB, which will need to get populated again.
Again, the PV feature of CCD should work (in theory) once the PV issue with the cluster has been resolved.

### User authentication

Currently, the system has no users, so no user authentication has been implemented. This means that anyone who knows 
the URL for your chamberlain installation can launch any workflow against it, query any running job, or request the
output of any completed job. This would obviously have to be resolved in a production setting.