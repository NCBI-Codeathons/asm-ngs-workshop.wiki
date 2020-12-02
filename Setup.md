A few basic things need to be set up before we can get to the actual work. In the interests of time and speed we have setup a You'll need to create and start a VM based on a snapshot we provide that has a lot of bioinformatics software pre-installed. As you know getting bioinformatics software installed is often a time-consuming task that we have done for you.

### Open an "Incognito window"

Go to https://console.cloud.google.com

### Log in

Log in using the email address and credentials you should have been emailed.

### Select project *asm-ngs-workshop*

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/projectlogin.png)

### Create a VM based on the asm-ngs-workshop image.

Go to Compute Engine->Virtual Machines -> VM Instances
_________________________________________________________
![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm1.png)

_________________________________________________________
Use the name "asm-ngs-$USER" with $USER replaced with your name

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm10.png)
_________________________________________________________

Set Region to "us-cental1 (Iowa)" and Zone to "us-cental1a"

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm11.png)
_________________________________________________________

In Machine Configuration, set to "e2-standard-8"

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm12.png)
_________________________________________________________

Change the standard Boot Disk by clicking on the Change button

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm13.png)
_________________________________________________________

Go to Snapshots and choose the "asm-ngs-workshop" image and then hit the select button at the bottom.

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm14.png)
_________________________________________________________

Set allow full Access to all Cloud APIs and allow HTTPs traffic and then hit the Create button at the bottom

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm15.png)

_________________________________________________________

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm7.png)
_________________________________________________________




1. Name your VM: asm-ngs-<username> 
    Use the user name from the email address you provided us to setup for the workshop
2. Change the Boot Disk 
    1. Click *Change*
    2. Click *Snapshots*
    3. Click *Snapshot* and scroll down and select the snapshot called *asm-ngs-workshop*
    4. Click the blue *Select* button at the bottom of the window
3. Leave the rest of the options at their default values and click the blue *Create* button at the bottom of the window.


### Log into your new VM

It will take a few minutes to create the new VM. Once it is running click the *SSH* button to the right of the VM list.
_________________________________________________________
![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm8.png)
_________________________________________________________

![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/createvm9.png)
_________________________________________________________

Once you can log into that VM you should create a Cloud Storage Bucket for the workshop with the following command.

```
gsutil mb gs://asm-ngs-$USER
```
_________________________________________________________
![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/bucket.png)
_________________________________________________________
Now you need to configure the sra-toolkit. 

```
vdb-config -i
```
_________________________________________________________
![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/vdb1.png)
_________________________________________________________
![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/vdb2.png)
_________________________________________________________

M for main
E to Enable remote access
G for GCP configuration
r for report instance identity
s for save
x for exit

### Log into your VM and authorize

You will need to log into your newly created VM by clicking the 'SSH' link.

### Authorize your VM to use google utilities

To use google cloud utilities you will need to give permissions to the google cloud tools access to your account. The following command gives the VM full access. We're doing this for simplicity in this workshop; you may want to grant more limited permissions you grant for your own work. 

Paste in the following command and follow the instructions. 

```bash
gcloud auth login
```
_________________________
![](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/gcloud.png)
_______________________

### Make sure your environment is up to date for the workshop

```bash
cp -r /etc/skel/* ~/
source ~/.bashrc
```

## Your setup should be done 

Continue to [[Project 1]]