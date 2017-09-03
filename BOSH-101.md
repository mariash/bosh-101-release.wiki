# Architecture of bosh-101

BOSH + gcp

BOSH + warden

# Deploying bosh-101

1. Prepare GCP environment and deploy jumpbox (bosh-bastion). See: https://github.com/cloudfoundry-incubator/bosh-google-cpi-release/blob/master/docs/bosh/README.md

   NOTE: Replace hashicorp/terraform:light with hashicorp/terraform:0.9.9 as per this issue: https://github.com/cloudfoundry-incubator/bosh-google-cpi-release/issues/222

1. On jumpbox get latest bosh cli: http://bosh.io/docs/cli-v2.html

1. Deploy BOSH director from jumpbox. See here: http://bosh.io/docs/init-google.html
  NOTE: on jumpbox bosh CLI v2 is available as bosh2.
```

mkdir -p ~/deployments/gcp
cf ~/deployments/gcp

bosh create-env ~/workspace/bosh-deployment/bosh.yml \
    --state=state.json \
    --vars-store=creds.yml \
    -o ~/workspace/bosh-deployment/gcp/cpi.yml \
    -v director_name=bosh \
    -v internal_cidr=10.0.0.0/24 \
    -v internal_gw=10.0.0.1 \
    -v internal_ip=10.0.0.6 \
    --var-file gcp_credentials_json=~/deployments/gcp/cf-sandbox-mshaldibina-a5788149acec.json \
    -v project_id=cf-sandbox-mshaldibina \
    -v zone=us-east1-d \
    -v tags=[internal] \
    -v network=bosh \
    -v subnetwork=bosh-us-east1
```

1. Deploy BOSH + warden CPI to that bosh director