# Welcome to the eks-cluster-deployment wiki!

EKS Deployment instructions.
1. I deployed my eks cluster with aws eksctl cli tool using the below code. 

`eksctl create cluster --name rackner-lab --region us-east-1 --nodegroup-name rackner-nodegroup --node-type t2.small --nodes 3 --nodes-min 1 --nodes-max 5 --managed --zones=us-east-1a,us-east-1b,us-east-1d`

In us-east-1 you might run into issues if you do not specify the correct zones for eks cluster nodes.


<img width="1423" alt="Screenshot 2024-03-05 at 11 21 20 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/d2382ddf-49f2-4d06-abd0-64912bc29f29">

Cloudformation will create a stack for new vpc and resources for your cluster, so go look at cloudformation in the console and make sure that the event are completed. Stack can take up to 20 min to complete.


2. Check to see if nodes are up running.

`kubectl get no`

<img width="887" alt="Screenshot 2024-03-05 at 11 24 29 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/76e2b8e5-fa35-42d1-b218-a8077778b29a">


3. Create deployment using nginx image and 3 replicas.

`kubectl create deploy nginx-deployment --image=nginx --port=80 --replicas=3 --dry-run=client -o yaml > nginx-deployment.yaml`

<img width="706" alt="Screenshot 2024-03-05 at 11 30 46 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/f2b03977-aac3-4ca3-ba01-58d9cd71d19f">

`k apply -f nginx-deployment.yaml`


4. Check deployment

`k get deploy -o wide`

<img width="1109" alt="Screenshot 2024-03-05 at 11 35 58 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/b2b22233-5e9f-40d5-a811-172395334147">


5. Create a service for nginx deployment with load balancer.

`k expose deploy nginx-deployment --type=LoadBalancer --name=rackner-eks-service`

<img width="1424" alt="Screenshot 2024-03-05 at 11 40 19 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/daeadc7b-d094-42c5-9edb-ffbd2cd9ed3c">


6. Deploy horizontal autoscaler to deployment.

`k autoscale deployment nginx-deployment --min=3 --max=10 --cpu-percent=50 --dry-run=client -o yaml > hpa.yaml
`
<img width="1107" alt="Screenshot 2024-03-05 at 11 45 36 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/4208d7d3-db29-46f0-9f8f-42d5f68fd29e">


7. Check to see if application is working my grabbing the dns name link.

<img width="1198" alt="Screenshot 2024-03-05 at 11 50 06 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/f9853175-5d63-4f33-9326-a2aa0964abc9">

Site is working!!!

<img width="1024" alt="Screenshot 2024-03-05 at 11 51 46 PM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/8401bb7b-4b70-420f-921b-16f81678c7e3">


8 Delete cluster and all resources so that you will not run up your bill.

`eksctl delete cluster --region=us-east-1 --name=rackner-lab`

<img width="1268" alt="Screenshot 2024-03-06 at 12 03 11 AM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/11d9ee1b-3eed-440b-9d8c-ca5f2a1eece6">


9. Delete old stack name from cloudformation if you are planning on relaunching stack with the same name.

`aws cloudformation delete-stack --stack-name eksctl-rackner-lab-cluster`

<img width="1323" alt="Screenshot 2024-03-06 at 12 10 12 AM" src="https://github.com/gump334/eks-cluster-deployment/assets/38082227/6cf68e93-69db-4aca-a594-373df56ac98d">



