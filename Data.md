Heirlooms are stored in S3.  Heirloom is designed to support storing files in using a specific convention across multiple regions.

For example, we can create an Heirloom with ID **v0.0.1** of a project named **red** and upload it to all us regions into a S3 bucket with **blue** prefixed and appended by the region name.

For example:

```
# heirloom setup -b blue -n red -r us-west-1 -r us-west-2 -r us-east-1
# heirloom upload -n red -i v0.0.1 -d /tmp/test
```

Will compress all files in the current working directory and upload it as illustrated below:

![Heirloom Example](images/heirloom01.png)

Bucket Prefixes
===============

Multiple projects can share a **Bucket Prefix**.  For example, we can setup project **yellow** to use the **blue** bucket prefix as well.

```
# heirloom setup -b blue -n yellow -r us-west-1 -r us-west-2 -r us-east-1
# heirloom upload -n yellow -i v0.0.1 -d /tmp/test
```

![Heirloom Example](images/heirloom02.png)

Names
=====

Heirlooms are stored using the following naming convention:

Unencrypted:

**s3://BUCKET_PREFIX-REGION/NAME/ID.tar.gz**

Encrypted:

**s3://BUCKET_PREFIX-REGION/NAME/ID.tar.gz.gpg**

For example, the above examples would be stored as follows:

**s3://blue-us-west-1/red/v0.0.1.tar.gz**

**s3://blue-us-west-2/red/v0.0.1.tar.gz**

**s3://blue-us-east-1/red/v0.0.1.tar.gz**

**s3://blue-us-west-1/yellow/v0.0.1.tar.gz**

**s3://blue-us-west-2/yellow/v0.0.1.tar.gz**

**s3://blue-us-east-1/yellow/v0.0.1.tar.gz**

If yellow had been encrypted, it would be stored as follows:

**s3://blue-us-west-1/yellow/v0.0.1.tar.gz.gpg**

**s3://blue-us-west-2/yellow/v0.0.1.tar.gz.gpg**

**s3://blue-us-east-1/yellow/v0.0.1.tar.gz.gpg**
