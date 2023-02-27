In this repo we have two NB showing how to:
* downloading a set of wav files from Object Storage to a local directory
* upload a set of wav files to OCI Object Storage

To have access to Object Storage you can use two kind of authorisations:
* Resource Principals
* API keys

If you're working **inside an OCI Data Science NB** you can use **Resource Principals (RP)**.

To have it correctly configured you need to:
* define a Dynamic Group
* insert all the NB in your compartment in that dynamic group
* authorise the dynamic group to access the bucket 

If you're working in your laptop you need to have a key-pair correctly configured. We assume in $HOME/.oci directory.

The code should work in both conditions:

```
#
# This code try to get an instance of OCIFileSystem
# first try using Resource Principal, otherwise use api keys
#
try:
    rps = oci.auth.signers.get_resource_principals_signer()

    # if here, we can use rp
    print("Using RP for auth...")

    fs = OCIFileSystem()
except:
    print("Using API Key for auth...")

    default_config = oci.config.from_file()

    # validate the default config file
    oci.config.validate_config(default_config)

    fs = OCIFileSystem(config="~/.oci/config", profile="DEFAULT")
```