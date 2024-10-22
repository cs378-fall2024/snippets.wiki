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
1. Make sure you are logged in to your VM as root. If not, run `sudo su -` to become root
1. `mkdir .dbt`
1. Move the keyfile from your home directory to `/root/.dbt/`. For example: `mv /home/shirley_cohen/cs378-fa2024-dbt.json /root/.dbt/`
1. `source dbt-env/bin/activate`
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

### Part 5: Test your configuration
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
21:37:48    job_execution_timeout_seconds: 1800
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

### Part 6: Create BigQuery Dataset
1. Create a dataset in BQ named `jaffle_shop` in the `us-central1` region
1. Open the file `/root/.dbt/profiles.yml` and change the value of the location field from `US` to `us-central1`

### Part 7: Run dbt
1. `cd jaffle_shop`
1. `dbt run`

The output should look similar to this:
```
(dbt-env) root@dbt:~/jaffle_shop# dbt run
00:14:26  Running with dbt=1.8.7
00:14:27  Registered adapter: bigquery=1.8.2
00:14:27  Found 2 models, 4 data tests, 479 macros
00:14:27  
00:14:28  Concurrency: 1 threads (target='dev')
00:14:28  
00:14:28  1 of 2 START sql table model jaffle_shop.my_first_dbt_model .................... [RUN]
00:14:30  1 of 2 OK created sql table model jaffle_shop.my_first_dbt_model ............... [CREATE TABLE (2.0 rows, 0 processed) in 2.27s]
00:14:30  2 of 2 START sql view model jaffle_shop.my_second_dbt_model .................... [RUN]
00:14:31  2 of 2 OK created sql view model jaffle_shop.my_second_dbt_model ............... [CREATE VIEW (0 processed) in 0.73s]
00:14:31  
00:14:31  Finished running 1 table model, 1 view model in 0 hours 0 minutes and 3.38 seconds (3.38s).
00:14:31  
00:14:31  Completed successfully
00:14:31  
00:14:31  Done. PASS=2 WARN=0 ERROR=0 SKIP=0 TOTAL=2
(dbt-env) root@dbt:~/jaffle_shop#
```
Take a look at the dbt models in `jaffle_shop/models/example` and look at the output in BQ. 

### Part 8: Configure dbt for python
So far, we have created SQL models with dbt. But we can also use dbt to create [python models](https://docs.getdbt.com/docs/build/python-models). On Google Cloud, the python runtime that dbt supports is pyspark which runs on Dataproc Serverless. Note that Dataproc requires a GCS bucket for storing its logs.   

1. Go to the GCP console and open the Cloud Storage page
1. Create a new bucket in us-central1 for storing the Dataproc logs
1. Go back to Cloud Shell and run: `gcloud services enable dataproc.googleapis.com` (to enable the Dataproc API)
1. Edit `/root/jaffle_shop/dbt_project.yml` by replacing the last line of the file from `+materialized: view` to `+materialized: table` 
1. Edit `/root/.dbt/profiles.yml` by making it look like this one:
```
jaffle_shop:
  outputs:
    dev:
      method: service-account
      keyfile: /home/root/.dbt/cs378-fa2024-dbt.json 
      dataset: jaffle_shop
      job_execution_timeout_seconds: 300
      job_retries: 1
      location: us-central1
      priority: interactive
      project: <YOUR_PROJECT_ID>
      threads: 1
      type: bigquery
      submission_method: serverless
      dataproc_batch:
        runtime_config:
          container_image: us-central1-docker.pkg.dev/solution-workspace/docker-repo/dataproc-vertexai:v3
      dataproc_region: us-central1
      gcs_bucket: <YOUR_GCS_BUCKET>
  target: dev
```
Note that the section starting from `submission_method:` to `gcs_bucket:` is new. Make sure you preserve the line indentation and replace `<YOUR_PROJECT_ID>` and `<YOUR_GCS_BUCKET>` with your own values. 

### Part 9: Test python configuration
1. `cd jaffle_shop`
1. `dbt debug`

The output should look similar to:
``` 
(dbt-env) root@dbt:~/jaffle_shop# dbt debug
01:23:12  Running with dbt=1.8.7
01:23:12  dbt version: 1.8.7
01:23:12  python version: 3.11.2
01:23:12  python path: /root/dbt-env/bin/python3
01:23:12  os info: Linux-6.1.0-26-cloud-amd64-x86_64-with-glibc2.36
01:23:13  Using profiles dir at /root/.dbt
01:23:13  Using profiles.yml file at /root/.dbt/profiles.yml
01:23:13  Using dbt_project.yml file at /root/jaffle_shop/dbt_project.yml
01:23:13  adapter type: bigquery
01:23:13  adapter version: 1.8.2
01:23:13  Configuration:
01:23:13    profiles.yml file [OK found and valid]
01:23:13    dbt_project.yml file [OK found and valid]
01:23:13  Required dependencies:
01:23:13   - git [OK found]

01:23:13  Connection:
01:23:13    method: service-account
01:23:13    database: cs378-fa2024
01:23:13    execution_project: cs378-fa2024
01:23:13    schema: jaffle_shop
01:23:13    location: us-central1
01:23:13    priority: interactive
01:23:13    maximum_bytes_billed: None
01:23:13    impersonate_service_account: None
01:23:13    job_retry_deadline_seconds: None
01:23:13    job_retries: 1
01:23:13    job_creation_timeout_seconds: None
01:23:13    job_execution_timeout_seconds: 1800
01:23:13    timeout_seconds: 300
01:23:13    client_id: None
01:23:13    token_uri: None
01:23:13    dataproc_region: us-central1
01:23:13    dataproc_cluster_name: None
01:23:13    gcs_bucket: cs378-fa2024-dataproc
01:23:13    dataproc_batch: {'runtime_config': {'container_image': 'us-central1-docker.pkg.dev/solution-workspace/docker-repo/dataproc-vertexai:v3'}}
01:23:13  Registered adapter: bigquery=1.8.2
01:23:14    Connection test: [OK connection ok]

01:23:14  All checks passed!
(dbt-env) root@dbt:~/jaffle_shop# 
```

### Part 10: Enable Private Google Access on subnetwork 
1. From the GCP Console, open the VPC page
1. Under VPC networks, select the default network
1. Click on the Subnets tab and locate the default subnet in us-central1
1. From the Subnet details page, click Edit to edit the default subnet
1. Change the Private Google Access option from off to on and save the changes

### Part 11: Create a python model
1. Create a python file in the `jaffle_shop/models/examples` folder called `my_third_dbt_model.py`
1. Copy the contents below into the file:
```
import json, pandas
import vertexai
from vertexai.generative_models import GenerativeModel

region = "us-central1"
model_name = "gemini-1.5-flash-001"
prompt = """Here is a list of names.
I want you to check if the names correspond to real airports. For each real airport, return its name along with 
its icao code, iata code, city, state or province, and country.
Return the results as json.
For example:
{"name": "Los Angeles International Airport": "icao": "KLAX", "iata": "LAX", "city": "Los Angelos", "state": "CA", "co
untry": "United States"},
{"name": "Adak Airport": "icao": "PADK", "iata": "ADK", "city": "Adak Island", "state": "AK", "country": "United State
s"}
Don't return the records which are not valid airports.

Below is the list of names:
"Los Angeles International Airport, United States"
"Adak Airport, United States"
"""

def model(dbt, session):

    dbt.config(materialized="table")
    vertexai.init(location=region)
    model = GenerativeModel(model_name)
    resp = model.generate_content([prompt])
    resp_text = resp.text.replace("```json", "").replace("```", "").replace("\n", "")
    print(resp_text)
    
    json_obj = json.loads(resp_text)
    df_airports = session.createDataFrame(json_obj) 
    return df_airports
```

### Part 11: Run the python model
1. Edit the `/root/.dbt/profiles.yml` and change `job_execution_timeout_seconds: 300`
 to `job_execution_timeout_seconds: 1800`
2. `cd jaffle_shop`
3. `dbt run --select my_third_dbt_model` (It should take 5-6 minutes to run. Meanwhile, go to Part 12 to check the running job.)

The output should look similar to this:
```
01:54:09  Running with dbt=1.8.7
01:54:10  Registered adapter: bigquery=1.8.2
01:54:10  Found 3 models, 4 data tests, 479 macros
01:54:10  
01:54:11  Concurrency: 1 threads (target='dev')
01:54:11  
01:54:11  1 of 1 START python table model jaffle_shop.my_third_dbt_model ................. [RUN]
01:54:11  BigQuery adapter: Submitting batch job with id: cb247ad5-106e-44a8-b8a2-392785997b3b
```

### Part 12: Review the output
1. From the GCP console, go to Batches Dataproc
1. Click on the running job to see the output
1. Wait 5-6 minutes and the job should complete successfully. 
1. When you come back to the Cloud Shell terminal, you should see the output from your job:

```
(dbt-env) root@dbt:~/jaffle_shop# dbt run --select my_third_dbt_model
01:52:03  Running with dbt=1.8.7
01:52:04  Registered adapter: bigquery=1.8.2
01:52:05  Found 3 models, 4 data tests, 479 macros
01:52:05  
01:52:05  Concurrency: 1 threads (target='dev')
01:52:05  
01:52:05  1 of 1 START python table model jaffle_shop.my_third_dbt_model ................. [RUN]
01:52:06  BigQuery adapter: Submitting batch job with id: 4c8029d0-13e5-498e-9dee-c0b8147ac4f7
01:57:57  1 of 1 OK created python table model jaffle_shop.my_third_dbt_model ............ [OK in 351.31s]
01:57:57  
01:57:57  Finished running 1 table model in 0 hours 5 minutes and 51.73 seconds (351.73s).
01:57:57  
01:57:57  Completed successfully
01:57:57  
01:57:57  Done. PASS=1 WARN=0 ERROR=0 SKIP=0 TOTAL=1
(dbt-env) root@dbt:~/jaffle_shop#
```

### Part 13: Configure the firewall
1. Edit `/etc/ssh/sshd_config`, replacing the line `#GatewayPorts no` to `GatewayPorts yes`.
1. Run the command: `service sshd restart`

### Part 14: Generate dbt documentation for your project
1. cd `/root/jaffle_shop`
1. `dbt docs generate` 

The output should look like:
```
(dbt-env) root@dbt:~/jaffle_shop# dbt docs generate
02:10:39  Running with dbt=1.8.7
02:10:40  Registered adapter: bigquery=1.8.2
02:10:40  Found 3 models, 4 data tests, 479 macros
02:10:40  
02:10:41  Concurrency: 1 threads (target='dev')
02:10:41  
02:10:41  Building catalog
02:10:43  Catalog written to /root/jaffle_shop/target/catalog.json
(dbt-env) root@dbt:~/jaffle_shop#
```
3. `dbt docs serve --port 8181`
The output should look like this:
```
(dbt-env) root@dbt:~/jaffle_shop# dbt docs serve --port 8181
02:13:25  Running with dbt=1.8.7
Serving docs at 8181
To access from your browser, navigate to: http://localhost:8181



Press Ctrl+C to exit.

```

### Part 15: Create the SSH tunnel
1. On your laptop, download and install the [google cloud SDK](https://cloud.google.com/sdk/docs/install-sdk)
1. Open a terminal/command prompt (depending on whether you're running OSX or Windows) 
1. Run `gcloud init` to initialize the SDK. Be sure to authenticate with your gmail account and select your project id when prompted
1. For Mac OS, run the following command to set up your SSH tunnel: `gcloud compute ssh dbt --project cs378-fa2024 --zone us-central1-c -- -NL 8181:localhost:8181` (Make sure to add your project id instead of `cs378-fa2024`)
 For Windows OS use this instead `gcloud compute ssh dbt --project cs378-fa2024 --zone us-central1-c -- -L 8181:localhost:8181` (Make sure to add your project id instead of `cs378-fa2024`)
1. Open a browser window and navigate to localhost:8181
1. You should see the generated DBT documentation for the jaffle_shop project
1. If you click on the green circle on the right-hand corner of the page, you should see the lineage graph of your 3 dbt models

### Part 15: Shutdown VM

_To avoid running out to GCP credits, we will need to get into the habit of stopping our VMs when we're not using them._

1. Go to the Compute Engine page on the GCP console
1. Select your instance and click Stop to shut down your VM
1. When you're ready to resume your work, go back to this page and click Start. The VM should start up within a minute. 

### Part 16: Resume Work
1. Go to the Compute Engine page on the GCP console
1. Select your instance and click Start to start up your VM
1. Open Cloud Shell and run these commands in the terminal:
1. `gcloud compute ssh --zone "us-central1-c" "dbt"`
1. `sudo su -`
1. `source dbt-env/bin/activate`
