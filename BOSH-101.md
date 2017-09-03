# Architecture of bosh-101

BOSH + gcp

BOSH + warden

# Deploying bosh-101

1. Prepare GCP environment and deploy jumpbox (bosh-bastion). See: https://github.com/cloudfoundry-incubator/bosh-google-cpi-release/blob/master/docs/bosh/README.md

   NOTE: Replace hashicorp/terraform:light with hashicorp/terraform:0.9.9 as per this issue: https://github.com/cloudfoundry-incubator/bosh-google-cpi-release/issues/222

1. Deploy BOSH director from jumpbox. See here: http://bosh.io/docs/init-google.html
  NOTE: on jumpbox bosh CLI v2 is available as bosh2.

1. Deploy BOSH + warden CPI to that bosh director