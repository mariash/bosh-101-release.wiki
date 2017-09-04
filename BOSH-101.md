# Architecture of bosh-101

BOSH-101 environment is deployed to GCP. It is managed by single BOSH director. That director is accessible via jumpbox (bosh-bastion) created via terraform. BOSH-101 director manages `bosh-101-classroom` deployment that consists of N VMs, where N is the number of students in classroom. Each VM has pre-installed local BOSH director with Warden CPI as well as downloaded BOSH CLI binary, simple release and stemcell.

# Deploying bosh-101

1. Prepare GCP environment and deploy jumpbox (`bosh-bastion`). See: https://github.com/cloudfoundry-incubator/bosh-google-cpi-release/blob/master/docs/bosh/README.md

   **NOTE**: Replace `hashicorp/terraform:light` with `hashicorp/terraform:0.9.9` as per this issue: https://github.com/cloudfoundry-incubator/bosh-google-cpi-release/issues/222

1. On jumpbox get latest bosh cli: http://bosh.io/docs/cli-v2.html

   ```
   wget https://s3.amazonaws.com/bosh-cli-artifacts/bosh-cli-2.0.28-linux-amd64

   sudo gem uninstall bosh_cli
   sudo rm /usr/bin/bosh2
   mv bosh-cli-2.0.28-linux-amd64 /usr/local/bin/bosh
   chmod +x /usr/local/bin/bosh
   ```

1. Deploy BOSH director from jumpbox. See here: http://bosh.io/docs/init-google.html

   ```
   mkdir ~/workspace
   git clone https://github.com/cloudfoundry/bosh-deployment ~/workspace/bosh-deployment

   bosh create-env ~/workspace/bosh-deployment/bosh.yml \
       --state=~/deployments/bosh-101/state.json \
       --vars-store=~/deployments/bosh-101/creds.yml \
       -o ~/workspace/bosh-deployment/gcp/cpi.yml \
       -o ~/workspace/bosh-deployment/gcp/service-account.yml \
       -o ~/workspace/bosh-deployment/jumpbox-user.yml \
       -v director_name=bosh-101 \
       -v internal_cidr=10.0.0.0/24 \
       -v internal_gw=10.0.0.1 \
       -v internal_ip=10.0.0.6 \
       -v project_id=cf-sandbox-mshaldibina \
       -v service_account=terraform@${project_id}.iam.gserviceaccount.com \
       -v zone=us-east1-d \
       -v tags=[internal,no-ip] \
       -v network=bosh \
       -v subnetwork=bosh-us-east
   
   bosh alias-env bosh-101 -e 10.0.0.6 --ca-cert <(bosh int ./creds.yml --path /director_ssl/ca)
   
   export BOSH_CLIENT=admin
   export BOSH_CLIENT_SECRET=`bosh int ./creds.yml --path /admin_password`   
   ```

1. Update cloud config:

   ```
   bosh -e bosh-101 update-cloud-config ~/workspace/bosh-deployment/gcp/cloud-config.yml \
       -v zone=us-east1-d \
       -v tags=[internal] \
       -v internal_cidr=10.0.0.0/24 \
       -v internal_gw=10.0.0.1 \
       -v network=bosh \
       -v subnetwork=bosh-us-east1
   ```
1. Upload stemcell:

   ```
   bosh -e bosh-101 upload-stemcell https://bosh.io/d/stemcells/bosh-google-kvm-ubuntu-trusty-go_agent
   ```

1. Deploy VMs with BOSH + warden CPI to that BOSH director:
   ```
   bosh -e bosh-101 -d bosh-101-classroom deploy ./deployment/bosh-101-classroom.yml \
    --vars-file=./deployment/bosh-101-vars.yml \
    -o ~/workspace/bosh-deployment/bosh-lite.yml \
    -o ~/workspace/bosh-deployment/bosh-lite-runc.yml \
    -o ~/workspace/bosh-deployment/jumpbox-user.yml \
    -o ./deployment/bosh-101-ops.yml \
    -v students_count=2
   ```
   * where `bosh-101-vars.yml` is the list of deployment variables (available in lastpass).
   * where 2 is the number of students, VMs with BOSH installed on them.

1. Save jumpbox SSH private key on jumpbox VM (currently in lastpass): 

   ```
   gcloud compute ssh bosh-bastion
   vim ~/.ssh/jumpbox.key
   chmod 600 ~/.ssh/jumpbox.key
   ```

1. To ssh to BOSH-lite VM (e.g. 10.0.0.4):

   ```
   ssh -i ~/.ssh/google_compute_engine -tt <BOSH_BASTION_USER>@<BOSH_BASTION_IP> ssh -i /home/<BOSH_BASTION_USER>/.ssh/jumpbox.key -tt jumpbox@10.0.0.4
   ```
   or you can use `./scripts/ssh 10.0.0.4`