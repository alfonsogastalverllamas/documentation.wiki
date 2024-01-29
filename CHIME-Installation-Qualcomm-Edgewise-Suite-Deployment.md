# Qualcomm Edgewise Suite Deployment Guide

This document is intended for individuals that need to deploy the Qualcomm Edgewise™ Suite. It provides the prerequisites prior to deployment and then the instructions for the deployment itself.

## Prerequisites

This section describes the system requirements that need to be fulfilled prior to performing the Edgewise deployment and configuration flow. This includes the following prerequisite topics:

 - Cloud Prerequisites
 - Workstation Requirements

### Cloud Prerequisites

This section lists all the prerequisites that are related to the Cloud cluster and associated services

**1. GKE Cluster**

Google Kubernetes Engine (GKE) Cluster should have:

**Version**

GKE Version should be v**1.26.5-gke-2700**.

**Node Pools**

You should have been created 4 node pools: 

- Single non-Spot node-pool for stateful pods (DBs): 

```
Name: NODE_STATEFUL_NAME
VM Type: e2-standard-8
Taints:
 Key: "gke-node-pool"
 Value: "edgewise-stateful"
 Effect: "NO_SCHEDULE"
Label:
 Key: "node-pool"
 Value: "edgewise-stateful"
```

- One non-Spot node-pool for management pods (Cluster Services):

```
Name: NODE_MANAGEMENT_NAME
VM Type: e2-standard-8
Taints:
 Key: "gke-node-pool"
 Value: "edgewise-management"
 Effect: "NO_SCHEDULE"
Label:
 Key: "node-pool"
 Value: "edgewise-management"
```

- One node-pool for SON services separated:

```
Name: NODE_WORKERS_NAME
VM Type: e2-highmem-8
Taints:
 Key: "gke-node-pool"
 Value: "edgewise-workers"
 Effect: "NO_SCHEDULE"
Label:
 Key: "node-pool"
 Value: "edgewise-workers"
```

- One node-pool for small services:

```
Name: "edgewise-services-s": NODE_SERVICES_NAME
VM Type: e2-highmem-4
Taints:
 Key: "gke-node-pool"
 Value: "edgewise-services-s"
 Effect: "NO_SCHEDULE"
Label:
 Key: "node-pool"
 Value: "edgewise-services-s"
```

**Cluster Subnet Firewall**

The following ports need to be opened in the firewall:

Ingress ports:
```
22 - SSH remote administration.
3389 - Remote Desktop Protocol (RDP).
443 - HTTPS secure web communication.
5433 - PostgreSQL database connections.
5444 - Apache Kafka database connections.
27017 - MongoDB database server communication.
3306 - MySQL database server communication.
111 - Network File System (NFS) protocol.
2046 - Secure audio/video streaming (SRTP).
2049 - Network File System (NFS) version 3.
2050 - Avaya VoIP Monitor Server.
4050 - Codima Remote TCP/IP Access Service.
6443 - Kubernetes API server communication.
8080 - HTTP alternative port.
```

Egress ports:
```
53 - DNS
443 - HTTPS secure web communication.
80 - Regular HTTP communication.
111 - Network File System (NFS) protocol.
2046 - Secure audio/video streaming (SRTP).
2049 - Network File System (NFS) version 3.
2050 - Avaya VoIP Monitor Server.
4050 - Codima Remote TCP/IP Access Service.
6443 - Kubernetes API server communication.
8080 - HTTP alternative port.
```

### Workstation Requirements