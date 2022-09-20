A few basic things need to be set up before we can get to the actual work. In the interests of time and speed we have setup a You'll need to create and start a VM based on a snapshot we provide that has a lot of bioinformatics software pre-installed. As you know getting bioinformatics software installed is often a time-consuming task that we have done for you.

### Open an "Incognito window"

Go to https://console.cloud.google.com

### Log in

Log in using the email address and credentials you should have been emailed.

### Select project *asm-ngs-workshop-2022*

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/projectlogin.png)

### Create a VM based on the asm-ngs-workshop-2022 image.

Go to Compute Engine->Virtual Machines -> VM Instances
_________________________________________________________
![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm1.png)

_________________________________________________________
Use the name "asm-ngs-$USER" with $USER replaced with your username

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm10.png)
_________________________________________________________

Set Region to "us-cental1 (Iowa)" and Zone to "us-cental1a"

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm11.png)
_________________________________________________________

In Machine Configuration, set to "e2-standard-8"

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm12.png)
_________________________________________________________

Change the standard Boot Disk by clicking on the Change button

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm13.png)
_________________________________________________________

Go to Custom Images and choose the "asm-ngs-workshop-2022" image and then hit the select button at the bottom.

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/custom_image_2.png)
_________________________________________________________

Set allow full Access to all Cloud APIs and allow HTTPs traffic and then hit the Create button at the bottom

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm15.png)

_________________________________________________________
### Log into your new VM

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm7.png)
_________________________________________________________
It will take a few minutes to create the new VM. Once it is running click the *SSH* button to the right of the VM list.
_________________________________________________________

It may take a few moments to make the connection, transfer SSH keys, etc.

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm8.png)
_________________________________________________________

If you successfully login you should be in the terminal and able to type commands in

![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/createvm9.png)
_________________________________________________________

Once you can log into that VM you should create a Cloud Storage Bucket for the workshop with the following command.

```
gsutil mb gs://asm-ngs-$USER
```
_________________________________________________________
![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/bucket.png)
_________________________________________________________

<!-- 
### Configure SRA toolkit

Now you need to configure the sra-toolkit. 

```
vdb-config -i
```
_________________________________________________________

Make sure the Enable remote access is configured (should have an X in the parentheses)
![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/vdb1.png)
_________________________________________________________
![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/vdb2.png)
_________________________________________________________

M for main
E to Enable remote access
G for GCP configuration
r for report instance identity
s for save
x for exit

-->

### Authorize your VM to use google utilities

To use google cloud utilities you will need to give permissions to the google cloud tools access to your account. The following command gives the VM full access. We're doing this for simplicity in this workshop; you may want to grant more limited permissions you grant for your own work. 

Paste in the following command and follow the instructions. 

```bash
gcloud auth login
```
_________________________
![](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/gcloud.png)
_______________________

### Make sure your environment is up to date for the workshop

```bash
cp -r /etc/skel/.??* /etc/skel/* ~/
source ~/.bashrc
```

## Your setup should be done 

Continue to [[Project 1]]

