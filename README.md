# KafkaStream [Python]

## Overview

This project demonstrates an end-to-end data streaming pipeline using Confluent Kafka Connect on Azure Kubernetes Service (AKS). The pipeline reads Avro-formatted travel data from Azure Blob Storage, applies a field masking transformation, and streams it into a Kafka topic for real-time consumption. Infrastructure is provisioned entirely through Terraform, and all Confluent Platform components are deployed via the Confluent Operator on Kubernetes.


---

## Methodology

### Stage 1 — Terraform Backend Setup

Terraform requires a remote backend to store its state file consistently across runs.
- Create a dedicated Resource Group in Azure, a Storage Account inside it, and a Storage Container inside that.
- Then retrieve the Storage Account key and configure the backend block in `main.tf` along with your Subscription ID.



### Stage 2 — Infrastructure Provisioning with Terraform

- All Azure infrastructure is provisioned from the `terraform/` folder. 
- This creates the AKS cluster, Azure Container Registry (ACR), and the Storage Account used for data. 
- The AKS node pool uses `Standard_D4s_v3` — 4 vCPUs and 16 GB RAM — sufficient for all Confluent components. 
- After apply, retrieve the created resource group name using `terraform output resource_group_name`.

### Stage 3 — AKS Cluster Configuration and Confluent Operator Installation

- Pull AKS credentials using `az aks get-credentials` to configure kubectl locally. 
- Switch the active namespace to `confluent` and verify connectivity with `kubectl get nodes`.
- Then add the Confluent Helm repository and install the Confluent for Kubernetes Operator — it manages the lifecycle of all Confluent Platform components going forward.

![alt text](images/image.png)

### Stage 4 — Azure Container Registry Setup and Docker Image Push

- Retrieve the ACR login server name from Terraform outputs and authenticate using `az acr login`. 
- Build the Docker image from the `connectors/` folder — on ARM Macs add `--platform linux/amd64`. 
- Push the image to ACR and verify it exists with `az acr repository list`.

![log-in-to-acr](images/image-1.png)

##### Docker Build
![alt text](images/image-2.png)

##### Docker Push
![alt text](images/image-3.png)

##### Verify ACR
![alt text](images/image-4.png)


### Stage 5 — Confluent Platform Deployment on Kubernetes

- The `confluent-platform.yaml` file defines all Confluent components — Zookeeper, Kafka (3 brokers), Kafka Connect, Schema Registry, ksqlDB, and Control Center.
- Replace the Connect image placeholder with your actual ACR image path, then apply the platform and producer app manifests.
- All pods are expected to reach `1/1 Running` within 15–20 minutes.
- Set up port forwarding to access Control Center at [http://localhost:9021](http://localhost:9021).

##### kubectl apply
![alt text](images/image-5.png)

##### All Pods Running 
![alt text](images/image-6.png)

##### Control Center
![alt text](images/image-7.png)

##### Cluster Overview
![alt text](images/image-8.png)



### Stage 6 — Kafka Topic Creation

- A Kafka topic named `expedia` is created with 3 partitions to match the 3 partitions in the Azure Blob Storage data.
- Forward the Connect pod on port 8083 in a dedicated terminal, then exec into `kafka-0` and run `kafka-topics --create` with replication factor 3 and 3 partitions.

##### Create Kafka Topic
![alt text](images/image-9.png)


### Stage 7 — Data Upload to Azure Blob Storage

- Avro data files are uploaded to the `data` container in the Terraform-provisioned storage account.
- The folder structure inside the container must match exactly what the connector expects:

```
topics/
└── expedia/
    ├── partition=0/
    │   └── expedia+0+0000000000.avro
    ├── partition=1/
    │   └── expedia+1+0000000000.avro
    └── partition=2/
        └── expedia+2+0000000000.avro
```

##### Data Upload to azure via command line
![alt text](images/image-10.png)

##### Data uploaded to azure container
![alt text](images/image-11.png)


### Stage 8 — Connector Configuration and Deployment

- Update `terraform/azure-source-cc.json` with the storage account name and key, container name set to `data`, topics set to `expedia`, and `topics.dir` set to `topics`.
- Add the MaskField transformer to mask the `date_time` field — replacing values like `2015-08-18 12:37:10` with `0000-00-00 00:00:00` during ingestion.
- Deploy by POSTing the config to the Kafka Connect REST API on `localhost:8083`.

##### Connector Deployment
![alt text](images/image-12.png)

![alt text](images/image-30.png)

### Stage 9 — Verification via Control Center

- Two terminals must stay open simultaneously — one forwarding port 8083 for the connector API and one forwarding port 9021 for Control Center.
- Browse to [http://localhost:9021](http://localhost:9021), navigate to Cluster → Topics → expedia → Messages, and confirm messages are appearing with `date_time` showing `0000-00-00 00:00:00`.

##### Port forward to 8083
![alt text](images/Screenshot-2026-03-10-152142.png)

![alt text](images/image-13.png)

##### Message Details
![alt text](images/image-14.png)


### Stage 10 — Output Topic and Stream Application

- Create a second topic `expedia_ext` with 3 partitions the same way as `expedia`.
- Then from the git root, verify topic names in `src/main.py`, build and push the `stream-app` Docker image to ACR, update the image path in `stream-app.yaml`.
- Then deploy with `kubectl apply`.
- Verify output messages appear in the `expedia_ext` topic via Control Center.

##### Creating Topic 'expedia_ext'
![alt text](images/image-15.png)

##### Build and push 'stream-app' to ACR
![alt text](images/image-16.png)
![alt text](images/image-17.png)

##### Deploy with 'kubectl apply'
![alt text](images/image-18.png)

##### New Topic Created
![alt text](images/image-19.png)

##### Messages in 'expedia_ext'
![alt text](images/image-20.png)

### Stage 11 — Visualization with ksqlDB

- Exec into `ksqldb-0` to access the ksqlDB prompt. 
- Create a stream `expedia_stream` backed by the `expedia_ext` topic with fields `id`, `hotel_id`, and `stay_category`. 
- Create a table `hotels_count` that groups by `stay_category` and counts total and distinct hotel IDs. 
- Run `SELECT * FROM hotels_count EMIT CHANGES` to see live results. 
- The pipeline flow can also be visualized in Control Center → Cluster → ksqlDB → Flow.

![alt text](images/image-21.png)

##### Running Queries in ksql
![alt text](images/image-22.png)
![alt text](images/image-23.png)

##### Real-time Stream Aggregation Output
![alt text](images/image-24.png)

##### ksqldb Control Center Overview
![alt text](images/image-25.png)

![alt text](images/image-26.png)

##### ksqlDB Flow Visualization in Control Center
![alt text](images/image-27.png)
![alt text](images/image-28.png)
![alt text](images/image-29.png)


### Stage 12 — Infrastructure Teardown

- Delete Kubernetes resources by running `kubectl delete` on `producer-app-data.yaml` and `confluent-platform.yaml`, then uninstall the operator with `helm uninstall confluent-operator`.

![alt text](images/image-31.png)

- From the `terraform/` folder, run `terraform destroy` to remove all Azure resources.

![alt text](images/image-32.png)



# Challenges & Solutions
 
---
 
## 1. `elastic-0` CrashLoopBackOff
 
**Cause:**
Producer pod started before Kafka brokers were ready.
 
**Solution:**
Added an `initContainer` to `producer.yaml` that polls `kafka-broker-api-versions` until Kafka is ready before starting the producer.
 
```yaml
initContainers:
- name: wait-for-kafka
  image: confluentinc/cp-kafka:7.8.0
  command:
  - /bin/sh
  - -c
  - |
    until kafka-broker-api-versions \
      --bootstrap-server kafka.confluent.svc.cluster.local:9071 \
      --command-config /mnt/kafka.properties; do
      echo "Waiting for Kafka to be ready..."
      sleep 10
    done
```
 
---
 
## 2. Missing `namespace` in `producer.yaml`
 
**Cause:**
`StatefulSet`, `Service`, and `Secret` were missing `namespace: confluent`.
 
**Solution:**
Added `namespace: confluent` to all three resources.
 
```yaml
metadata:
  name: elastic
  namespace: confluent  # ✅ added
```
 
 
---
 
## 3. Kafka Had No Resource Limits
 
**Cause:**
Missing `podTemplate.resources` on Kafka could cause OOM kills on a constrained node.
 
**Solution:**
Added resource requests and limits to Kafka in `confluent.yaml`.
 
```yaml
podTemplate:
  resources:
    requests:
      cpu: 200m
      memory: 1Gi
    limits:
      cpu: 500m
      memory: 2Gi
```
 
---

# Conclusion
---
This project is a hands-on demonstration of Kafka Streams in action — consuming real travel data from the expedia topic, processing it in real time using a Python stream application, and producing enriched results into expedia_ext. The entire pipeline from Azure Blob Storage ingestion to live ksqlDB aggregations runs seamlessly on AKS, with Terraform handling all infrastructure and the Confluent Operator managing every component on Kubernetes. It showcases how Kafka Streams, even in Python, can power lightweight yet production-grade real-time data pipelines on the cloud with minimal operational overhead.

What makes this pipeline elegant is its simplicity — data gets masked, streamed, transformed, and visualized entirely within the Kafka ecosystem. No extra tools, no unnecessary hops. Just a clean, scalable, production-ready architecture that shows exactly what modern cloud-native data engineering looks like in practice.

---