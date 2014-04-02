Key concepts for Heirloom:

**Bucket Prefix:** Bucket Prefix is the prefix name of the S3 bucket for archives. 

**Name:** Name of the archive. Can map to logical peices of an app (bootstrap, app, web, etc).

**ID:** ID of the archive. An archive can have multiple versions. These versions may map back to an SCM version, or other human identifier (0.0.1).

**Catalog:** List of known Heirlooms in a given account and region. this is kept in SimpleDB.

# Setup

This will assume you have Ruby 1.9.2 or higher installed on your system.  To install heirloom, run:

```
gem install heirloom
```

Next, you need to setup your config file. By default, heirloom will look for it in **$HOME/.heirloom.yml**

```
default:
  access_key: XXX
  secret_key: YYY
  metadata_region: us-west-2
```

Thats it!  You can get started using Heirloom!

# Usage

Lets run setup with all three us regions and put metadata catalog in default region specified in the config file:

```
# heirloom setup -n demo -b brettweaver -r us-west-1 -r us-west-2 -r us-east-1 
2012-09-04 08:55:36 -0700 INFO : Adding demo to catalog.
2012-09-04 08:55:37 -0700 INFO : Creating bucket brettweaver-us-west-1 in us-west-1.
2012-09-04 08:55:40 -0700 INFO : Creating bucket brettweaver-us-west-2 in us-west-2.
2012-09-04 08:55:42 -0700 INFO : Creating bucket brettweaver-us-east-1 in us-east-1.
2012-09-04 08:55:43 -0700 INFO : Creating domain demo in us-west-1.
2012-09-04 08:55:45 -0700 INFO : Setup complete.
```

Now that the Heirloom has been added to the catalog, you can upload your first Heirloom. I will upload a tmp directory on my machine and encrypt it:

```
bweaver in ~/code/heirloom.wiki ( 08:59:20 || master )
# heirloom upload -n demo -d /tmp/demo -i 0.0.1 -s SuperSecret
2012-09-04 08:59:33 -0700 INFO : Archiving with: `cd /tmp/demo && tar czf /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20120904-17054-1wu8wox test.txt`
2012-09-04 08:59:33 -0700 INFO : Secret provided. Encrypting.
2012-09-04 08:59:33 -0700 INFO : Adding entry 0.0.1.
2012-09-04 08:59:34 -0700 INFO : Uploading s3://brettweaver-us-east-1/demo/0.0.1.tar.gz.gpg
2012-09-04 08:59:35 -0700 INFO : Adding attribute s3://brettweaver-us-east-1/demo/0.0.1.tar.gz.gpg.
2012-09-04 08:59:36 -0700 INFO : Uploading s3://brettweaver-us-west-2/demo/0.0.1.tar.gz.gpg
2012-09-04 08:59:36 -0700 INFO : Adding attribute s3://brettweaver-us-west-2/demo/0.0.1.tar.gz.gpg.
2012-09-04 08:59:37 -0700 INFO : Uploading s3://brettweaver-us-west-1/demo/0.0.1.tar.gz.gpg
2012-09-04 08:59:38 -0700 INFO : Adding attribute s3://brettweaver-us-west-1/demo/0.0.1.tar.gz.gpg.
2012-09-04 08:59:39 -0700 INFO : Upload complete.
```

This Heirloom can then be tagged with additional information.

```
# heirloom tag -n demo -i 0.0.1 -a status -u demo
2012-09-04 08:58:24 -0700 INFO : Tagged demo (0.0.1): status = demo.
```

Information about the archive can be viewed:

```
# heirloom show -n demo -i 0.0.1 -a
{
  "id": "0.0.1",
  "encrypted": "true",
  "built_at": "2012-09-04T15:59:33Z",
  "bucket_prefix": "brettweaver",
  "built_by": "bweaver@SDGL104689e7a.local",
  "us-east-1-s3-url": "s3://brettweaver-us-east-1/demo/0.0.1.tar.gz.gpg",
  "us-east-1-http-url": "http://s3.amazonaws.com/brettweaver-us-east-1/demo/0.0.1.tar.gz.gpg",
  "us-east-1-https-url": "https://s3.amazonaws.com/brettweaver-us-east-1/demo/0.0.1.tar.gz.gpg",
  "us-west-1-s3-url": "s3://brettweaver-us-west-1/demo/0.0.1.tar.gz.gpg",
  "us-west-1-http-url": "http://s3-us-west-1.amazonaws.com/brettweaver-us-west-1/demo/0.0.1.tar.gz.gpg",
  "us-west-1-https-url": "https://s3-us-west-1.amazonaws.com/brettweaver-us-west-1/demo/0.0.1.tar.gz.gpg",
  "us-west-2-s3-url": "s3://brettweaver-us-west-2/demo/0.0.1.tar.gz.gpg",
  "us-west-2-http-url": "http://s3-us-west-2.amazonaws.com/brettweaver-us-west-2/demo/0.0.1.tar.gz.gpg",
  "us-west-2-https-url": "https://s3-us-west-2.amazonaws.com/brettweaver-us-west-2/demo/0.0.1.tar.gz.gpg",
  "status": "demo"
}
```

The Heirloom can then be downloaded from any region (downloading does not require access to metadata if bucket_prefix and region are both specified):

```
# heirloom download -n demo -i 0.0.1 -o /tmp/demo_out -s SuperSecret
2012-09-04 09:01:46 -0700 INFO : Downloading s3://brettweaver-us-west-1/demo/0.0.1.tar.gz.gpg from us-west-1.
2012-09-04 09:01:47 -0700 INFO : Secret provided. Decrypting archive.
2012-09-04 09:01:47 -0700 INFO : Writing archive to '/tmp/demo_out/0.0.1.tar.gz'.
2012-09-04 09:01:47 -0700 INFO : Download complete.
```

Other AWS accounts can be authorized to download the Heirloom:

```
# heirloom authorize -n demo -i 0.0.1 -a test@test.com
2012-09-04 09:02:43 -0700 INFO : Authorizing test@test.com.
2012-09-04 09:02:50 -0700 INFO : Authorization complete.
```

When we are done with this Heirloom, we can destroy it:

```
# heirloom destroy -n demo -i 0.0.1 
2012-09-04 09:03:39 -0700 INFO : Destroying demo 0.0.1
```

We can also teardown the domain and its associated S3 Bucket and SimpleDB domain.

```
# heirloom teardown -n demo
2012-09-04 09:05:16 -0700 INFO : Destroying bucket brettweaver-us-east-1 in us-east-1.
2012-09-04 09:05:17 -0700 INFO : Destroying bucket brettweaver-us-west-2 in us-west-2.
2012-09-04 09:05:18 -0700 INFO : Destroying bucket brettweaver-us-west-1 in us-west-1.
2012-09-04 09:05:19 -0700 INFO : Destroying domain demo in us-west-1.
2012-09-04 09:05:20 -0700 INFO : Deleting demo from catalog.
```
