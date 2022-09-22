Create instance template
========================

Creating the instance template we use in Project 3 can be done on the web console or on the commandline. Here's the command-line equivalent to create an instance template using the `asm-ngs-workshop-2022` disk image and an `e2-medium` instance type.

```bash
gcloud compute instance-templates create project3 \
    --project=ncbi-asm-ngs-workshop --machine-type=e2-medium \
    --network-interface=network=default,network-tier=PREMIUM \
    --maintenance-policy=MIGRATE --provisioning-model=STANDARD \
    --service-account=75612801392-compute@developer.gserviceaccount.com \
    --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append \
    --create-disk=auto-delete=yes,boot=yes,device-name=project3,image=projects/ncbi-asm-ngs-workshop/global/images/asm-ngs-workshop-2022,mode=rw,size=100,type=pd-balanced \
    --no-shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring \
    --reservation-affinity=any
```
