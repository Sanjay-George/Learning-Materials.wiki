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