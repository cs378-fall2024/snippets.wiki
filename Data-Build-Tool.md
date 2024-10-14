Follow this guide to get your GCP project ready for development with dbt.

_Only one person per group needs to go through this setup._ 

### Part 1: Create the VM
1. From the GCP console, click on the Activate Cloud Shell icon (on the top-right side of the page).
1. Wait a few minutes until the Cloud Shell Editor comes up and click on the Open in new window icon to bring up the editor in a new window. Run the following commands in the shell:
1. `gcloud services enable compute` (and authorize Cloud Shell if prompted)
1. `` PROJECT_NUMBER=`gcloud projects describe $GOOGLE_CLOUD_PROJECT --format="value(projectNumber)"` ``
1. `gcloud compute instances create dbt --project=$GOOGLE_CLOUD_PROJECT --zone=us-central1-c 
--machine-type=e2-medium --network-interface=network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=default 
--maintenance-policy=MIGRATE --provisioning-model=STANDARD 
--service-account=${PROJECT_NUMBER}-compute@developer.gserviceaccount.com 
--scopes=https://www.googleapis.com/auth/cloud-platform 
--tags=http-server,https-server 
--create-disk=auto-delete=yes,boot=yes,device-name=dbt,image=projects/debian-cloud/global/images/debian-12-bookworm-v20241009,mode=rw,size=20,type=pd-balanced --no-shielded-secure-boot --shielded-vtpm 
--shielded-integrity-monitoring --labels=goog-ec-src=vm_add-gcloud --reservation-affinity=any`

You should see a message similar to:<br>
```
Created [https://www.googleapis.com/compute/v1/projects/cs378-fa2024/zones/us-central1-c/instances/dbt].
WARNING: Some requests generated warnings:
 - Disk size: '20 GB' is larger than image size: '10 GB'. You might need to resize the root repartition manually if the operating system does not support automatic resizing. See https://cloud.google.com/compute/docs/disks/add-persistent-disk#resize_pd for details.

NAME: dbt
ZONE: us-central1-c
MACHINE_TYPE: e2-medium
PREEMPTIBLE: 
INTERNAL_IP: 10.128.0.34
EXTERNAL_IP: 34.10.197.13
STATUS: RUNNING
```

### Part 2: Install dbt on your VM
