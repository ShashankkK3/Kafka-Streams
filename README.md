## 1. Create a Storage Account in Azure for Terraform State
Terraform requires a remote backend to store its state file. Follow these steps:

### **Option 1: Using Azure Portal (Web UI)**
1. **Log in to [Azure Portal](https://portal.azure.com/)**  
2. Navigate to **Resource Groups** and click **Create**.  
3. Enter a **Resource Group Name**, select a **Region**, and click **Review + Create**.  
4. Once the Resource Group is created, go to **Storage Accounts** and click **Create**.  
5. Fill in the required details:  
   - **Storage Account Name**  
   - **Resource Group** (Select the one you just created)  
   - **Region** (Choose your preferred region)  
   - **Performance**: Standard  
   - **Redundancy**: Locally Redundant Storage (LRS)  
6. Click **Review + Create** and then **Create**.  
7. Once created, go to the **Storage Account** → **Containers** → Click **+ Container**.  
8. Name it `tfstate` (as example) and set **Access Level** to Private.  

### **Option 2: Using Azure CLI**
1. **Log in to Azure:**  
   ```bash
   az login
   ```  
   This will open a browser for authentication.

2. **Select Your Azure Subscription (if multiple exist):**  
   ```bash
   az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
   ```  

3. **Create a Resource Group:**  
   ```bash
   az group create --name <RESOURCE_GROUP_NAME> --location <AZURE_REGION>
   ```  

4. **Create a Storage Account:**  
   ```bash
   az storage account create --name <STORAGE_ACCOUNT_NAME> --resource-group <RESOURCE_GROUP_NAME> --location <AZURE_REGION> --sku Standard_LRS
   ```  

5. **Create a Storage Container:**  
   ```bash
   az storage container create --name <CONTAINER_NAME> --account-name <STORAGE_ACCOUNT_NAME>
   ```  

## 2. Get Your Azure Subscription ID

### **Option 1: Using Azure Portal (Web UI)**
1. **Go to [Azure Portal](https://portal.azure.com/)**  
2. Click on **Subscriptions** in the left-hand menu.  
3. You will see a list of your subscriptions.  
4. Choose the subscription you want to use and copy the **Subscription ID**.  

### **Option 2: Using Azure CLI**
Retrieve it using Azure CLI:  
```bash
az account show --query id --output tsv
```  

## 3. Update Terraform Configuration
Modify `main.tf` and replace placeholders with your actual values.

- **Edit the backend block in `main.tf`:**
  ```hcl
  terraform {
    backend "azurerm" {
      resource_group_name  = "<RESOURCE_GROUP_NAME>"
      storage_account_name = "<STORAGE_ACCOUNT_NAME>"
      container_name       = "<CONTAINER_NAME>"
      key                  = "terraform.tfstate"
    }
  }
  provider "azurerm" {
    features {}
    subscription_id = "<SUBSCRIPTION_ID>"
  }
  ```  

## 4. Deploy Infrastructure with Terraform
Run the following Terraform commands:

```bash
terraform init
terraform plan -out terraform.plan
terraform apply terraform.plan
```  

## 5. Verify Resource Deployment in Azure
After Terraform completes, verify that resources were created:

1. **Go to the [Azure Portal](https://portal.azure.com/)**  
2. Navigate to **Resource Groups** → **Find `<RESOURCE_GROUP_NAME>`**  
3. Check that the resources (Storage Account, Databricks, etc.) are created.  

Alternatively, check via CLI:  
```bash
az resource list --output table
az resource list --resource-group <RESOURCE_GROUP_NAME> --output table
``` 
## 6. Generate Kubeconfig file (auth file for communication with AKS)
```bash
terraform output -raw kube_config > kubeconfig.yaml
``` 
It will generate the file kubeconfig.yaml in current directory.

To make this file as default use the command:
```bash
export KUBECONFIG=$(pwd)/kubeconfig.yaml
``` 
You can adapt this command for you OS and env.
## 7. Install Confluent Hub Client
  - You can find the installation manual [here](https://docs.confluent.io/home/connect/confluent-hub/client.html)
  - Create a custom docker image
  - For running the azure connector, you can create your own docker image. Create your azure connector image and build it.

## 8. Launch Confluent for Kubernetes
### Create a namespace
- Create the namespace to use:
  ```bash
  kubectl create namespace confluent
  ```
- Set this namespace to default for your Kubernetes context:
  ```bash
  kubectl config set-context --current --namespace confluent
  ```
### Install Confluent for Kubernetes
- Add the Confluent for Kubernetes Helm repository:
  ```bash
  helm repo add confluentinc https://packages.confluent.io/helm
  helm repo update
  ```
- Install Confluent for Kubernetes:
  ```bash
  helm upgrade --install confluent-operator confluentinc/confluent-for-kubernetes
  ```
## 9. Create your own connector's image
- Create your own connector's docker image using provided Dockerfile and use it in confluent-platform.yaml
### Install Confluent Platform
- Install all Confluent Platform components:
  ```bash
  kubectl apply -f ./confluent-platform.yaml
  ```
- Install a sample producer app and topic:
  ```bash
  kubectl apply -f ./producer-app-data.yaml
  ```
- Check that everything is deployed:
  ```bash
  kubectl get pods -o wide 
  ```
### View Control Center
- Set up port forwarding to Control Center web UI from local machine:
  ```bash
  kubectl port-forward controlcenter-0 9021:9021
  ```
- Browse to Control Center: [http://localhost:9021](http://localhost:9021)
## 10. Create a kafka topic
- The topic should have at least 3 partitions because the azure blob storage has 3 partitions. Name the new topic: "expedia".
## 11. Prepare the azure connector configuration
## 12. Upload the connector file through the API
## 13. Implement you KStream application
- Kafka Stream application made via [faust library](https://github.com/robinhood/faust)
- Build [KStream Docker Image](Dockerfile) - insert valid Azure image registry here
  ```bash
  $ docker build -t image-registry/your-project-id/kstream-app:1.0
  ```
- Push KStream image to Container Registry
  ```bash
  $ docker push image-registry/your-project-id/kstream-app:1.0
  ```
- Run you KStream app container in the K8s kluster alongside with Kafka Connect. Don't forger to update [Kubernetes deployment](kstream-app.yaml)
  with valid registry for your image
  ```bash
  $ kubectl create -f kstream-app.yaml
  ```
## 14. Destroy Infrastructure (Optional)
To remove all deployed resources, run:
```bash
terraform destroy
```
