# Authentication

Specify client authentication in the properties file like so:

```
s3proxy.authorization=aws-v4
s3proxy.identity=<access-key>
s3proxy.credential=<secret-key>
```

`s3proxy.authorization` accepts `aws-v4`, `aws-v2`, `aws-v2-or-v4` or `none`.  The identity and credential are S3Proxy's own access key and secret key, which clients sign with; they are unrelated to the backend's `jclouds.identity` and `jclouds.credential`.  Authentication misconfiguration can cause spurious client failures.  Ensure that you have NTP enabled on all machines: S3Proxy refuses a request whose date is more than 15 minutes from its own clock.  If all else fails you can disable s3proxy authentication via:

```
s3proxy.authorization=none
```

# curl debugging

You can use `curl` to debug s3proxy when authentication is disabled (see above):

* list buckets in a storage account: `curl http://<proxy>/`
* list blobs in a bucket: `curl http://<proxy>/<bucketname>`
* add a new bucket: `curl -X PUT http://<proxy>/<newbucketname>`
* add a new blob to a bucket: `curl -X PUT -T <filename> http://<proxy>/<bucketname>/<newblobname>`

# Logging

Debug logging reveals more information about requests:

```
java -DLOG_LEVEL=debug -jar s3proxy --properties s3proxy.conf
```

Trace logging shows the client requests and server responses:

```
java -DLOG_LEVEL=trace -jar s3proxy --properties s3proxy.conf
```

Trace logs include request headers, so treat them as sensitive. Jetty's own logging has a separate level, `-DJETTY_LOG_LEVEL=debug`. The Docker image reads the level from the `LOG_LEVEL` environment variable.