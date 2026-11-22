What each storage backend cannot do is maintained in the README, in the [Limitations](https://github.com/gaul/s3proxy#limitations) section and its table of per-backend gaps. That section is kept in step with the code and replaces the lists this page used to hold.

The backends S3Proxy supports are `aws-s3`, `azureblob`, `filesystem`, `google-cloud-storage`, `openstack-swift`, `sftp` and `transient`; see the [storage backend examples](Storage-backend-examples) for how to configure each. Atmos, Backblaze B2 and the other backends that S3Proxy 2.x reached through jclouds are no longer available.
