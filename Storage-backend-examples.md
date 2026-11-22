Each example is a complete properties file. The `s3proxy.*` lines at the top configure S3Proxy itself and are the same for every backend:

```
s3proxy.endpoint=http://127.0.0.1:8080
s3proxy.authorization=aws-v4
s3proxy.identity=local-identity
s3proxy.credential=local-credential
```

`s3proxy.identity` and `s3proxy.credential` are what clients sign with; they are unrelated to the backend's `jclouds.identity` and `jclouds.credential`. See [Authentication](https://github.com/gaul/s3proxy#authentication) in the README. The examples below show only the backend lines.

The supported values of `jclouds.provider` are `aws-s3`, `azureblob`, `filesystem`, `google-cloud-storage`, `openstack-swift`, `sftp` and `transient`. Names from earlier releases (`aws-s3-sdk`, `s3`, `azureblob-sdk`, `google-cloud-storage-sdk`, `openstack-swift-sdk`, `filesystem-nio2`, `transient-nio2`) are still accepted as aliases. Backends that S3Proxy 2.x reached through jclouds, such as Backblaze B2 and Rackspace Cloud Files, are no longer available.

The README describes [backend credentials](https://github.com/gaul/s3proxy#backend-credentials), including session tokens and rotation, and [what each backend cannot do](https://github.com/gaul/s3proxy#limitations).

### Amazon S3

```
jclouds.provider=aws-s3
jclouds.region=us-east-1
jclouds.identity=AKIAIOSFODNN7EXAMPLE
jclouds.credential=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

`jclouds.region` defaults to `us-east-1`. Temporary credentials add `jclouds.session-token`. Leave `jclouds.identity` and `jclouds.credential` out to use the AWS SDK's default credentials chain: environment, profile, container and instance role.

### S3-compatible services

Any service that speaks the S3 API uses the same provider with `jclouds.endpoint` naming the service, never a bucket:

```
jclouds.provider=aws-s3
jclouds.endpoint=https://objects.example.com
jclouds.region=us-east-1
jclouds.identity=xxxxxxxxxxxxxxxxxxxx
jclouds.credential=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Three settings adapt to services that differ from AWS:

* `s3proxy.aws-s3.conditional-writes` is `native` by default; set it to `emulated` when the service does not implement conditional PUT.
* `s3proxy.aws-s3.chunked-encoding-enabled` is `true` by default; set it to `false` when the service rejects chunked (`aws-chunked`) uploads.
* `s3proxy.aws-s3.strip-etag-quotes` is `false` by default; set it to `true` for a service that compares ETag conditions against unquoted ETags, a [Ceph Reef bug](https://tracker.ceph.com/issues/68712).

### Azure Blob Storage: account key

```
jclouds.provider=azureblob
jclouds.identity=ACCOUNT
jclouds.credential=ACCOUNT_KEY
```

`jclouds.endpoint` defaults to `https://ACCOUNT.blob.core.windows.net`; set it for a sovereign cloud or an emulator.

### Azure Blob Storage: shared access signature

```
jclouds.provider=azureblob
jclouds.endpoint=https://ACCOUNT.blob.core.windows.net
jclouds.session-token=sv=...&sig=...
```

### Azure Blob Storage: managed identity

With no credentials at all, S3Proxy uses [DefaultAzureCredential](https://learn.microsoft.com/en-us/java/api/com.azure.identity.defaultazurecredential), which reads the environment, the workload identity token file, managed identity and the developer tools:

```
jclouds.provider=azureblob
jclouds.endpoint=https://ACCOUNT.blob.core.windows.net
jclouds.identity=
jclouds.credential=
```

`s3proxy.azureblob.auth` names the mode outright (`key`, `sas`, `bearer` or `default`) instead of leaving it to be inferred; `bearer` presents `jclouds.session-token` as a Microsoft Entra access token. Two more settings:

* `s3proxy.azureblob.etag` is `opaque` by default and `native` to pass Azure's own ETags through.
* `s3proxy.azureblob.versioning=true` asserts that the storage account has blob versioning on, so that S3 versioning requests are honored.

### Google Cloud Storage

`jclouds.identity` is the project ID and `jclouds.credential` is the contents of a service account's JSON key:

```
jclouds.provider=google-cloud-storage
jclouds.identity=my-project
jclouds.credential={"type": "service_account", "project_id": "my-project", ...}
```

A properties file continues a long value onto the next line with a trailing backslash. With the Docker image it is simpler to mount the key and set `JCLOUDS_CREDENTIAL_FILE` to its path.

Leave `jclouds.credential` empty to use [application default credentials](https://cloud.google.com/docs/authentication/application-default-credentials). An OAuth access token obtained elsewhere goes in `jclouds.session-token`.

`s3proxy.google-cloud-storage.etag` is `md5` by default, reporting the MD5 of an object as its ETag.

### OpenStack Swift: Keystone v3

```
jclouds.provider=openstack-swift
jclouds.endpoint=https://keystone.example.com:5000/v3
jclouds.identity=user1
jclouds.credential=password
openstack-swift-sdk.project-name=project1
openstack-swift-sdk.user-domain-name=Default
openstack-swift-sdk.project-domain-name=Default
openstack-swift-sdk.region=RegionOne
```

The project name is required; both domains default to `Default`, and the region may be left out. Keystone v2 and application credentials are not supported.

### OpenStack Swift: tempauth

An endpoint whose path ends in `/auth/v1.0` selects Swift's own tempauth:

```
jclouds.provider=openstack-swift
jclouds.endpoint=http://swift.example.com:8080/auth/v1.0
jclouds.identity=test:tester
jclouds.credential=testing
```

### SFTP

```
jclouds.provider=sftp
jclouds.endpoint=sftp://sftp.example.com:22/
jclouds.identity=sftp-user
jclouds.credential=sftp-password
s3proxy.sftp.basedir=/s3proxy
s3proxy.sftp.host-key=SHA256:...
```

The backend is experimental and requires the server's host-key fingerprint. See [SFTP.md](https://github.com/gaul/s3proxy/blob/master/docs/SFTP.md).

### Local filesystem

```
jclouds.provider=filesystem
jclouds.filesystem.basedir=/var/lib/s3proxy
```

The directory must exist. Each bucket is a directory beneath it.

### In memory

```
jclouds.provider=transient
```

Everything is lost when S3Proxy stops, which suits tests.

### Several backends at once

Give `--properties` once per backend and assign buckets to each with the [bucket locator](Middleware-bucket-locator).
