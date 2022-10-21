[Getting Started with GCP](https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/getting_started)

## Authentication
Two ways to authenticate:
* Install google cloud SDK on local machine and run `gcloud auth application-default login`
* **OR**
* Create a new service account with minimum required permission (Principle of Least Privilege). Generate new JSON key for the SA and download it. Store the path of the key on local in environment variable `GOOGLE_APPLICATION_CREDENTIALS={{path}}`


## VM
### Images
https://cloud.google.com/compute/docs/images/os-details

### Startup script 
To run a script when VM boots up (cloud init)
https://cloud.google.com/compute/docs/instances/startup-scripts/linux

**Issues**

**1. Start up script doesn't execute due to `bad interpreter`error:**

![image](https://user-images.githubusercontent.com/10389062/197178739-fd2fc2a5-175d-4df0-a86f-9e320191bda5.png)

**Cause**: Line endings in Windows/DOS (CRLF) are different from UNIX (LF). So while writing the start up script in VSCode / Notepad++, CRLF might be used by default.

**Solution:**
https://stackoverflow.com/questions/14219092/bash-script-and-bin-bashm-bad-interpreter-no-such-file-or-directory

## NETWORKING
### NAT
Without NAT, VMs without public IPs can't connect to internet.

https://cloud.google.com/nat/docs/overview

https://cloud.google.com/nat/docs/set-up-manage-network-address-translation
