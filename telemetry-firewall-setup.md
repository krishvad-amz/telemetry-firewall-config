# Enable Ingress Firewall for Telemetry Ingestion (Ports 3021, 8883)

## 🔧 What Was Done

The following commands were executed to allow telemetry traffic from approved vendor IPs into the VM via TCP ports **3021** and **8883**.

### Firewall Rule Created

gcloud compute firewall-rules create azpot-dmz1-telemetry-ingress \
  --project=corp-nao-dmzp2 \
  --network=azpot-dmz1-vpc1 \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:3021,tcp:8883 \
  --source-ranges=216.121.133.207/32,99.241.183.105/32,35.183.28.52/32 \
  --target-tags=telemetry-enabled

### VM Tagged

gcloud compute instances add-tags azpot-work1-vpc1-usc1-nw1ml1-wrks3 \
  --project=corp-nao-work1 \
  --zone=us-central1-a \
  --tags=telemetry-enabled

### Logs

kvadlama@CA-1055-C4830:~$ gcloud compute firewall-rules list \
  --project=corp-nao-dmzp2 \
  --filter='network:"azpot-dmz1-vpc1" AND (allowed:tcp:3021 OR allowed:tcp:8883)' \
  --format="table(name, direction, sourceRanges, targetTags, allowed)"
kvadlama@CA-1055-C4830:~$ gcloud compute firewall-rules create azpot-dmz1-telemetry-ingress \
  --project=corp-nao-dmzp2 \
  --network=azpot-dmz1-vpc1 \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:3021,tcp:8883 \
  --source-ranges=216.121.133.207/32,99.241.183.105/32,35.183.28.52/32 \
  --target-tags=telemetry-enabled
Creating firewall...⠹Created [https://www.googleapis.com/compute/v1/projects/corp-nao-dmzp2/global/firewalls/azpot-dmz1-telemetry-ingress].                                         
Creating firewall...done.                                                                                                                                                           
NAME                          NETWORK          DIRECTION  PRIORITY  ALLOW              DENY  DISABLED
azpot-dmz1-telemetry-ingress  azpot-dmz1-vpc1  INGRESS    1000      tcp:3021,tcp:8883        False
kvadlama@CA-1055-C4830:~$ gcloud compute instances add-tags azpot-work1-vpc1-usc1-nw1ml1-wrks3 \
  --project=corp-nao-work1 \
  --zone=us-central1-a \
  --tags=telemetry-enabled
Updated [https://www.googleapis.com/compute/v1/projects/corp-nao-work1/zones/us-central1-a/instances/azpot-work1-vpc1-usc1-nw1ml1-wrks3].
