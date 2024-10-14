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

Your output should look similar to:<br>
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

### Part 2: Connect to your VM
1. `gcloud compute ssh --zone "us-central1-c" "dbt"` 
1. Type `Y` to continue
1. Hit Return to leave the passphrase empty

Your output should look similar to:
```
Updating project ssh metadata...workingUpdated [https://www.googleapis.com/compute/v1/projects/cs378-fa2024].                                               
Updating project ssh metadata...done.                                                                                                                       
Waiting for SSH key to propagate.
Warning: Permanently added 'compute.7694114862252738854' (ED25519) to the list of known hosts.
Linux dbt 6.1.0-26-cloud-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.112-1 (2024-09-30) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
```

### Part 3: Install OS updates, python, and dbt
1. `sudo su -`
1. `apt-get update`
1. `apt install git -y`
1. `apt install python3`
1. `apt install python3.11-venv -y`
1. `python3 -m venv dbt-env`
1. `source dbt-env/bin/activate`
1. `pip install dbt-bigquery`
1. `dbt --version`

The output from the previous command should look like this:
```
Core:
  - installed: 1.8.7
  - latest:    1.8.7 - Up to date!

Plugins:
  - bigquery: 1.8.2 - Up to date!
```

### Part 4: Grant permissions and download keyfile
1. Open a new tab and bring up the GCP console
1. Open the IAM page
1. Locate your compute engine default service account and click on the pencil to the right of it
1. Replace the role Editor with Owner and click Save
1. Open the Service Accounts page
1. Locate your compute engine default service account and click the three vertical dots next to it
1. Choose the Manage keys option
1. Click the Add Key button and select Create new key
1. Choose JSON for the key type and click Create
1. Save the keyfile to your local machine as `cs378-fa2024-dbt.json`
1. Open the Compute Engine page
1. Next to your VM, you should see an SSH option
1. Click the down arrow next to the SSH option and choose Open in browser window
1. Click Authorize when prompted
1. Click the Upload File option at the top of the SSH window
1. Browse to `cs378-fa2024-dbt.json` and choose the upload file option
1. Once the file has been copied, you can close the SSH browser window

### Part 4: Configure dbt
1. Go back to the Cloud Shell editor (and click Reconnect if your session timed-out)
1. Move the keyfile from your home directory to `/root/.dbt`. For example: `mv /home/shirley_cohen/cs378-fa2024-dbt.json /root/.dbt`
1. `dbt init jaffle_shop`
1. Enter `1` for bigquery
1. Enter `2` for service_account
1. Enter `/root/.dbt/cs378-fa2024-dbt.json` when prompted for your keyfile
1. Enter your project id. If you don't know it, bring up a new tab to Cloud Shell and run the command: `echo $GOOGLE_CLOUD_PROJECT`
1. Enter `jaffle_shop` for the dataset  
1. Enter `1` for number of threads
1. Accept the default value for the `job_execution_timeout_seconds`
1. Enter `1` for US

The output from the previous command should look similar to:
```
21:35:13  Profile jaffle_shop written to /root/.dbt/profiles.yml using target's profile_template.yml and your supplied values. Run 'dbt debug' to validate the connection.
```

### Part 5: Test your dbt install
1. `cd jaffle_shop`
1. `dbt debug`

The output should look like this:
```
(dbt-env) root@dbt:~/jaffle_shop# dbt debug
21:37:47  Running with dbt=1.8.7
21:37:47  dbt version: 1.8.7
21:37:47  python version: 3.11.2
21:37:47  python path: /root/dbt-env/bin/python3
21:37:47  os info: Linux-6.1.0-26-cloud-amd64-x86_64-with-glibc2.36
21:37:48  Using profiles dir at /root/.dbt
21:37:48  Using profiles.yml file at /root/.dbt/profiles.yml
21:37:48  Using dbt_project.yml file at /root/jaffle_shop/dbt_project.yml
21:37:48  adapter type: bigquery
21:37:48  adapter version: 1.8.2
21:37:48  Configuration:
21:37:48    profiles.yml file [OK found and valid]
21:37:48    dbt_project.yml file [OK found and valid]
21:37:48  Required dependencies:
21:37:48   - git [OK found]

21:37:48  Connection:
21:37:48    method: service-account
21:37:48    database: cs378-fa2024
21:37:48    execution_project: cs378-fa2024
21:37:48    schema: jaffle_shop
21:37:48    location: US
21:37:48    priority: interactive
21:37:48    maximum_bytes_billed: None
21:37:48    impersonate_service_account: None
21:37:48    job_retry_deadline_seconds: None
21:37:48    job_retries: 1
21:37:48    job_creation_timeout_seconds: None
21:37:48    job_execution_timeout_seconds: 300
21:37:48    timeout_seconds: 300
21:37:48    client_id: None
21:37:48    token_uri: None
21:37:48    dataproc_region: None
21:37:48    dataproc_cluster_name: None
21:37:48    gcs_bucket: None
21:37:48    dataproc_batch: None
21:37:48  Registered adapter: bigquery=1.8.2
21:37:49    Connection test: [OK connection ok]

21:37:49  All checks passed!
(dbt-env) root@dbt:~/jaffle_shop#
```