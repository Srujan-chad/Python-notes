Experiment 1: Creating a Virtual Machine

Objective

To use the Google Cloud Console within a Google Cloud Skills Boost lab
environment to create, configure, and connect to a Compute Engine virtual
machine instance.

Procedure
1. Sign in to https://www.skills.google.com and open the lab "Creating a
   Virtual Machine" (Lab ID 1427) using the direct access link.
2. Read the lab overview and objectives panel, then click Start Lab.
3. Wait for the lab environment to provision. Once ready, note the Username,
   Password, and Project ID shown in the left-hand Lab Details panel - do
   not close this panel.
4. Click Open Google Cloud Console (it opens in a new incognito tab) and
   sign in using only the provided temporary credentials, accepting the
   terms of service.
5. In the Navigation Menu, go to Compute Engine -> VM instances, enabling
   the Compute Engine API if prompted.
6. Click Create Instance, enter a name, and choose a region/zone and a
   machine type (e.g., e2-medium).
7. Under Boot disk, choose an image (e.g., Debian GNU/Linux); leave other
   options at their defaults unless the lab instructions state otherwise.
8. Click Create and wait for the green status indicator confirming the VM is
   RUNNING.
9. Click the SSH button next to the instance to open an in-browser terminal
   session to the VM.
10. Run basic verification commands inside the VM to confirm the guest OS is
    reachable.
11. Return to the Skills Boost tab and click Check my progress to validate
    the task and view the score.
12. Click End Lab once finished to release the temporary environment.

Commands


gcloud compute instances list
gcloud compute instances describe INSTANCE_NAME --zone=ZONE


uname -a
df -h
cat /etc/os-release


Experiment 2: Getting Started with Cloud Shell and gcloud

Objective

To become familiar with the Cloud Shell environment and the gcloud CLI (Task
1 and Task 2), and to use the gcloud CLI to create a Compute Engine VM
instance (Task 3), reinforcing command-line resource provisioning as an
alternative to the Console GUI used in Experiment 1.

Procedure
1. Start Lab 320 and note the temporary credentials and Project ID.
2. (Task 1) Open the console and activate Cloud Shell; explore the toolbar
   (Editor, terminal, Web Preview) and run gcloud version and gcloud config
   list to inspect the pre-authenticated session.
3. (Task 2) Set the default project, region, and zone using gcloud config
   set, then list enabled services and available compute images to confirm
   connectivity to the relevant APIs.
4. (Task 3) Create a Compute Engine VM instance entirely from Cloud Shell
   using gcloud compute instances create, specifying a machine type and
   zone.
5. Verify the instance with gcloud compute instances list and describe it
   for more detail.
6. SSH into the new VM directly from Cloud Shell using gcloud compute ssh.
7. Return to Skills Boost, check progress for each task, and End Lab.

Commands


gcloud version
gcloud config list
gcloud config set project PROJECT_ID
gcloud config set compute/zone ZONE
gcloud services list --enabled
gcloud compute images list --filter="family:debian"

gcloud compute project-info describe --format="value(commonInstanceMetadata.items.google-compute-default-zone)"


gcloud compute instances create cloudshell-vm --zone=ZONE --machine-type=e2-micro --image-family=debian-12 --image-project=debian-cloud
gcloud compute instances list
gcloud compute ssh cloudshell-vm --zone=ZONE


Experiment 3: Multiple VPC Networks: Explore Benefits of Using Multiple VPC Networks

Objective

To create multiple custom-mode VPC networks with distinct subnets and
firewall rules, and to observe how VPCs isolate and organise resources in
Google Cloud.

Procedure
1. Start Lab 2047 and note the temporary credentials and Project ID.
2. Open the console -> VPC Network -> VPC networks and review the existing
   default network.
3. Create a new custom-mode VPC network (e.g., vpc-a) with a subnet in a
   chosen region.
4. Create a second custom-mode VPC network (e.g., vpc-b) with a subnet in
   the same or a different region.
5. Create firewall rules for each VPC allowing SSH and ICMP traffic, since
   custom-mode networks have no implicit allow rules.
6. Launch a VM instance in vpc-a and another VM instance in vpc-b.
7. From the VM in vpc-a, attempt to ping or SSH to the internal IP of the VM
   in vpc-b and observe that it fails, since the networks are isolated by
   default.
8. Confirm that connectivity to another VM within the same VPC succeeds.
9. Optionally, configure VPC Peering between vpc-a and vpc-b and re-test
   connectivity to observe the isolation being selectively lifted.
10. Review the outcome, clean up the created resources, check progress, and
    End Lab.

Commands

gcloud compute networks create vpc-a --subnet-mode=custom
gcloud compute networks subnets create subnet-a --network=vpc-a --region=REGION --range=10.10.0.0/24
gcloud compute networks create vpc-b --subnet-mode=custom
gcloud compute networks subnets create subnet-b --network=vpc-b --region=REGION --range=10.20.0.0/24


gcloud compute firewall-rules create allow-ssh-icmp-a --network=vpc-a --allow=tcp:22,icmp
gcloud compute firewall-rules create allow-ssh-icmp-b --network=vpc-b --allow=tcp:22,icmp
gcloud compute networks list
gcloud compute networks subnets list


Experiment 4: App Engine: Qwik Start - Python/Java

Objective

To deploy a sample Python or Java application to Google App Engine's
standard environment from Cloud Shell inside a Skills Boost lab, and to
understand Platform-as-a-Service (PaaS) deployment.

Procedure
1. Start Lab 698 from skills.google.com and note the temporary credentials
   and Project ID.
2. Open the Google Cloud Console with the temporary credentials and activate
   Cloud Shell from the toolbar.
3. Confirm the active project with gcloud config list.
4. Obtain the sample Hello World App Engine source as instructed by the lab
   (e.g., the appengine/standard_python3/hello_world sample).
5. Inspect the app.yaml file to see the configured runtime.
6. Deploy the application using gcloud app deploy from within the sample
   directory.
7. Confirm the target project and region when prompted (the App Engine
   region is fixed for the lifetime of a project).
8. Wait for the deployment to complete, then open the app using gcloud app
   browse or the printed URL.
9. Confirm the expected "Hello, World!" (or lab-specific) message renders in
   the browser.
10. Return to Skills Boost, click Check my progress, then End Lab.

Commands


gcloud config list project
git clone https://github.com/GoogleCloudPlatform/python-docs-samples
cd python-docs-samples/appengine/standard_python3/hello_world
gcloud app deploy
gcloud app browse


Experiment 5: Cloud Storage Buckets

Objective

To create a Cloud Storage bucket, and to upload, list, copy, and manage
objects and their access control using both the Google Cloud Console and
gcloud storage commands.

Procedure
1. Start Lab 700 and note the temporary credentials and Project ID.
2. Open the console and navigate to Cloud Storage -> Buckets.
3. Click Create Bucket, choose a globally unique name, select a region, the
   Standard storage class, and uniform access control.
4. Upload a sample file into the bucket using the Upload Files button.
5. Open Cloud Shell and verify the object listing with gcloud storage ls.
6. Copy an object into the bucket using gcloud storage cp, and preview it
   from the console.
7. If required by the lab, make an object publicly readable and access it
   through its public URL.
8. Delete the object and, finally, the bucket to clean up the environment.

Commands


gcloud storage buckets create gs://BUCKET_NAME --location=REGION
gcloud storage cp sample.txt gs://BUCKET_NAME/
gcloud storage ls gs://BUCKET_NAME
gcloud storage objects update gs://BUCKET_NAME/sample.txt --predefined-acl=publicRead


Experiment 6: Cloud Functions: Create and Deploy a Cloud Function to Automate a Task Based on a Cloud Storage Event

Objective

To create and deploy a Cloud Function, using the Console GUI, that is
automatically triggered by a Cloud Storage event (such as a file upload) to
automate a task.

Procedure
1. Start Lab 704 and note the temporary credentials and Project ID.
2. Open the console and navigate to Cloud Functions, enabling the Cloud
   Functions and Cloud Build APIs if prompted.
3. Click Create Function, enter a name and region, and set the Trigger type
   to Cloud Storage with event type "On (finalizing/creating) file",
   selecting or creating the target bucket.
4. Proceed to the Code step, choose a runtime (e.g., Node.js or Python), and
   use the inline editor to write a simple function that logs the uploaded
   file's name and bucket, as directed by the lab.
5. Set the entry point to match the function name in the code, then click
   Deploy.
6. Wait for the deployment status to turn green (Active).
7. Test the trigger by uploading a file into the configured Cloud Storage
   bucket.
8. Open Cloud Functions -> Logs to confirm the function executed and logged
   the expected output.
9. Check progress in Skills Boost, then End Lab.

Commands


exports.processFile = (event, context) => {
  console.log(`File: ${event.name} uploaded to bucket: ${event.bucket}.`);
};


gcloud functions logs read processFile --limit=20


Experiment 7: App Engine: Deploy a Web Application with Automatic Scaling Enabled

Objective

To deploy a web application on App Engine with automatic scaling explicitly
configured through app.yaml, executed entirely from Cloud Shell.

Procedure
1. Start Lab 1157 and note the temporary credentials and Project ID.
2. (Task 1) Open the console and activate Cloud Shell; confirm the active
   project configuration and prepare the sample web application source as
   directed by the lab.
3. (Task 2) Edit the app.yaml file to add an automatic_scaling block
   defining min_instances, max_instances, and target_cpu_utilization.
4. Deploy the application using gcloud app deploy from Cloud Shell.
5. Open the deployed application URL using gcloud app browse to confirm it
   is live.
6. Optionally, generate repeated requests (e.g., using curl in a loop) to
   observe additional instances spin up under App Engine -> Instances in the
   console.
7. Check progress in Skills Boost for both tasks, then End Lab.

Commands


runtime: python39
automatic_scaling:
  min_instances: 1
  max_instances: 5
  target_cpu_utilization: 0.65


gcloud config list project
gcloud app deploy
gcloud app browse
gcloud app instances list


Experiment 8: Google Kubernetes Engine: Qwik Start

Objective

To create a Google Kubernetes Engine (GKE) cluster and deploy a
containerised application to it using kubectl, within a Skills Boost lab.

Procedure
1. Start Lab 911 and note the temporary credentials, Project ID, and zone.
2. Open the console -> Kubernetes Engine -> Clusters, enabling the
   Kubernetes Engine API if prompted.
3. From Cloud Shell, create a cluster with a default node pool using gcloud
   container clusters create.
4. Fetch cluster credentials to configure kubectl using gcloud container
   clusters get-credentials.
5. Deploy a sample container image (e.g., the hello-app image) using kubectl
   create deployment.
6. Expose the deployment as a Service of type LoadBalancer.
7. Retrieve the external IP address of the service and access the
   application in a browser.
8. Scale the deployment and observe the additional pods being created.
9. Clean up by deleting the service and the cluster.

Commands


gcloud container clusters create my-cluster --num-nodes=2 --zone=ZONE
gcloud container clusters get-credentials my-cluster --zone=ZONE
kubectl create deployment hello-server --image=gcr.io/google-samples/hello-app:1.0
kubectl expose deployment hello-server --type=LoadBalancer --port=8080
kubectl get service hello-server
