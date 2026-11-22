Welcome to the S3Proxy wiki. The [README](https://github.com/gaul/s3proxy#readme) is the place to start: it covers [installation and configuration](https://github.com/gaul/s3proxy#usage-without-docker), [backend credentials](https://github.com/gaul/s3proxy#backend-credentials) and each backend's [limitations](https://github.com/gaul/s3proxy#limitations).

## Configuration

* [Storage backend examples](Storage-backend-examples)
* [Storage backend compatibility](Storage-backend-compatibility)
* [Azure authentication](Azure-authentication)
* [SSL support](SSL-support)
* [Metrics](Metrics)
* [SFTP backend](https://github.com/gaul/s3proxy/blob/master/docs/SFTP.md)
* [Tips](Tips) on authentication, debugging with curl and logging

## Middlewares

* [Bucket aliasing](Middleware-alias-blobstore)
* [Bucket locator](Middleware-bucket-locator), for several backends at once
* [Bucket prefix scoping](Middleware-prefix-blobstore)
* [Encryption](Middleware-encryption)
* [Eventual consistency modeling](Middleware---eventual-consistency)
* [Large object mocking](Middleware-large-object-mocking)
* [Latency](Middleware-latency)
* [No cache override](Middleware-no-cache)
* [Read-only](Middleware-read-only)
* [Regex rename blobs](Middleware-regex)
* [Sharded backend containers](Middleware-sharded-backend)
* [Storage class override](Middleware-storage-class-override)
* [User metadata replacer](Middleware-user-metadata-replacer)

## Using S3Proxy

* [Client compatibility list](Client-compatibility-list)
* [Using S3Proxy in Java projects](Using-S3Proxy-in-Java-projects), including the JUnit extension
