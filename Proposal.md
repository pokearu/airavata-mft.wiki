# Project Proposal - Team pika-pika

The Airavata MFT project focuses on file transfer across multiple cloud providers in a secure way in chunks. It brings up a framework that helps Airavata to transfer user job data from his data store to the HPC Clusters. 

## Problem statement

Our problem statement includes the current scenario of MFT, which currently has support only for 3 protocols namely SCP, Local and S3. Moreover, the system is currently not a standalone system, as it only binds to an existing service that requires MFT rather than a user directly talking to it. Furthermore, it is not deployed in a distributed environment to enable better scalability and fault tolerance. 

## Proposed Solution

We plan on making the system more usable by exposing an API, through which users can seamlessly integrate with their systems. This enables MFT to act as a standalone system that can be accessed by users and developers alike.

Also, to enable fault tolerance and scalability we look to provide the service in a distributed environment.

We plan to extend the functionality of MFT by bringing up support for other protocols.

## Implementation plan
## Phase 1

We plan to expose the user API by developing an API gateway that provides HTTP/REST endpoints for the user to interact with the MFT framework. This API enables functionality for the user to submit a transfer request and view the progress of the transfer.

## Phase 2

After that, we plan to add protocols for transferring files between HPC clients such as Azure, Google Cloud Storage, etc which the current system lacks.

## Phase 3

We plan to then deploy the system in an orchestration environment such as Kubernetes. On top of that, we plan to explore different service mesh technologies and use the one which is best suited for the current MFT architecture.

## Extra Communication Links

[MFT Project Errors](https://lists.apache.org/thread.html/ra5c9c440a14cc9b6134f3261447e52390d0d7c9dfe93338141e708f7%40%3Cdev.airavata.apache.org%3E)

[MFT Dashboard](https://lists.apache.org/thread.html/r6564088c48d20b556be95b930dd1cab946dc8ba073cd445a8f2c9a70%40%3Cdev.airavata.apache.org%3E)

[Resource and Secret Service Backend](https://lists.apache.org/thread.html/rd7c21f388be5404b77fb56398dacca47afca3de1b37db165b5d8a6da%40%3Cdev.airavata.apache.org%3E)

[MFT - GCS/AWS Support](https://lists.apache.org/thread.html/rc0fadd042b9d604e1130feb29ee6c8afd591b20e2978e612717f3e0f%40%3Cdev.airavata.apache.org%3E)

