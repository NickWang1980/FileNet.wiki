## Steps in brief.
Deploying IBM Cloud Pak for Automation on Amazon Elastic Kubernetes Service (EKS) would involve several steps:

1. Set up an EKS cluster: You would need to create an EKS cluster in your AWS account, and configure the necessary permissions and network settings.
>1.1  Create an IAM role: You will need to create an IAM role that will be used by the EKS cluster to access other AWS services.

>1.2  Create an EKS cluster: Use the AWS Management Console, AWS CLI, or SDKs to create the EKS cluster. You will need to specify the IAM role created earlier, as well as other settings such as the cluster name, Kubernetes version, and the VPC and subnets to use.

>1.3  Configure kubeconfig: After the EKS cluster is created, you will need to configure `kubeconfig` on your local machine to be able to interact with the cluster.

>1.4  Create worker nodes: Create worker nodes (EC2 instances) for the EKS cluster. The worker nodes will run the pods and services in the cluster.

>1.5  Connect worker nodes to the cluster: Use the AWS Management Console, AWS CLI, or SDKs to connect the worker nodes to the EKS cluster.

>1.6  Test the cluster: Test the cluster to ensure that it is running and that you can interact with it.

***
* Download the IBM Cloud Pak for Business Automation: You would need to download the IBM Cloud Pak for Business Automation from the IBM website.

***
* Create a namespace: Create a namespace in the EKS cluster to deploy the Cloud Pak for Business Automation in.
***
* Deploy the Cloud Pak for Business Automation: Use the Kubernetes command line interface (CLI) to deploy the Cloud Pak for Business Automation onto the EKS cluster. You can use either Helm or OperatorHub to deploy the Cloud Pak.

***
* Configure the Cloud Pak for Business Automation: You would need to configure the necessary settings for the Cloud Pak for Business Automation, such as creating a secret for the Cloud Pak's license.

***
* Run any necessary post-deployment configurations: After the Cloud Pak for Business Automation is deployed, you may need to run any necessary post-deployment configurations such as setting up authentication and access control.

***
5. Test the Cloud Pak for Business Automation: Finally, you would need to test the Cloud Pak for Business Automation to ensure that it is working as expected.



## Planning


## EKS setup

