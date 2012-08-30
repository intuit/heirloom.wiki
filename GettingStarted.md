Three key concepts for Heirloom:

**Base:** This is the name of the container for archives.  A base can store multiple archives, it will usually map to a project.

**Name:** Name of the acrhive. Can map to logical peices of an app (bootstrap, app, web, etc).

**ID:** ID of the archive. An archive can have multiple version. May map back to SCM version. 

By default the metadata and files are put in us-west-1.  However they can be specified in any domain, lets run setup with all three us regions and put metadata in us-west-2:

```
# heirloom setup -b bweaver-heirloom-dev01 -n test -r us-west-1 -r us-west-2 -r us-east-1 -m us-west-2
2012-08-29 20:11:18 -0700 INFO : Bucket 'bweaver-heirloom-dev01-us-west-1' does not exist in 'us-west-1'.
2012-08-29 20:11:18 -0700 INFO : Creating bucket bweaver-heirloom-dev01-us-west-1 in us-west-1.
2012-08-29 20:11:18 -0700 INFO : Bucket 'bweaver-heirloom-dev01-us-west-2' does not exist in 'us-west-2'.
2012-08-29 20:11:18 -0700 INFO : Creating bucket bweaver-heirloom-dev01-us-west-2 in us-west-2.
2012-08-29 20:11:20 -0700 INFO : Bucket 'bweaver-heirloom-dev01-us-east-1' does not exist in 'us-east-1'.
2012-08-29 20:11:20 -0700 INFO : Creating bucket bweaver-heirloom-dev01-us-east-1 in us-east-1.
2012-08-29 20:11:21 -0700 INFO : Domain 'test' does not exist in 'us-west-2'.
2012-08-29 20:11:21 -0700 INFO : Creating domain test in us-west-2.
2012-08-29 20:11:23 -0700 INFO : Setup complete.
```

I can now upload an archive. I will upload a tmp directory on my machine and encrypt it:

```
# heirloom upload -b bweaver-heirloom-dev01 -n test -i 1.0.0 -r us-west-1 -r us-west-2 -r us-east-1 -m us-west-2 -d /tmp/test_archive -s TheSecret
2012-08-29 20:17:23 -0700 INFO : Building Heirloom '/var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20120829-29730-1hq2uhr' from '/tmp/test_archive'.
2012-08-29 20:17:23 -0700 INFO : Archiving with: `cd /tmp/test_archive && tar czf /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20120829-29730-1hq2uhr test.txt`
2012-08-29 20:17:23 -0700 INFO : Secret provided. Encrypting.
2012-08-29 20:17:23 -0700 INFO : Create artifact record 1.0.0.
2012-08-29 20:17:24 -0700 INFO : Build complete.
2012-08-29 20:17:24 -0700 INFO : Uploading s3://bweaver-heirloom-dev01-us-west-1/test/1.0.0.tar.gz
2012-08-29 20:17:24 -0700 INFO : Adding attribute s3://bweaver-heirloom-dev01-us-west-1/test/1.0.0.tar.gz.
2012-08-29 20:17:25 -0700 INFO : Uploading s3://bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz
2012-08-29 20:17:26 -0700 INFO : Adding attribute s3://bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz.
2012-08-29 20:17:28 -0700 INFO : Uploading s3://bweaver-heirloom-dev01-us-east-1/test/1.0.0.tar.gz
2012-08-29 20:17:28 -0700 INFO : Adding attribute s3://bweaver-heirloom-dev01-us-east-1/test/1.0.0.tar.gz.
2012-08-29 20:17:29 -0700 INFO : Upload complete.
```

This archive can then be tagged with additional information.

```
# heirloom tag -n test -m us-west-2 -i 1.0.0 -a 'specs' -u 'passing'
2012-08-29 20:19:03 -0700 INFO : Tagged test (1.0.0): specs = passing.
```

Information about the archive can be viewed:

```
# heirloom show -n test -m us-west-2 -i 1.0.0
{
  "id": "1.0.0",
  "encrypted": "true",
  "built_at": "2012-08-30T03:17:23Z",
  "base": "bweaver-heirloom-dev01",
  "built_by": "bweaver@SDGL104689e7a.local",
  "us-west-1-s3-url": "s3://bweaver-heirloom-dev01-us-west-1/test/1.0.0.tar.gz",
  "us-west-1-http-url": "http://s3-us-west-1.amazonaws.com/bweaver-heirloom-dev01-us-west-1/test/1.0.0.tar.gz",
  "us-west-1-https-url": "https://s3-us-west-1.amazonaws.com/bweaver-heirloom-dev01-us-west-1/test/1.0.0.tar.gz",
  "us-west-2-s3-url": "s3://bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz",
  "us-west-2-http-url": "http://s3-us-west-2.amazonaws.com/bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz",
  "us-west-2-https-url": "https://s3-us-west-2.amazonaws.com/bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz",
  "us-east-1-s3-url": "s3://bweaver-heirloom-dev01-us-east-1/test/1.0.0.tar.gz",
  "us-east-1-http-url": "http://s3.amazonaws.com/bweaver-heirloom-dev01-us-east-1/test/1.0.0.tar.gz",
  "us-east-1-https-url": "https://s3.amazonaws.com/bweaver-heirloom-dev01-us-east-1/test/1.0.0.tar.gz",
  "specs": "passing"
}
```

The archive can then be downloaded from any region (downloading does not require access to metadata):

```
# heirloom download -b bweaver-heirloom-dev01 -n test -r us-west-2 -i 1.0.0 -o /tmp -x -s TheSecret
2012-08-29 20:21:14 -0700 INFO : Downloading s3://bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz from us-west-2.
2012-08-29 20:21:15 -0700 INFO : Secret provided. Decrypting archive.
2012-08-29 20:21:15 -0700 INFO : Extracting archive to '/tmp'.
2012-08-29 20:21:15 -0700 INFO : Download complete
```

Other AWS accounts can be authorized to download the archive:

```
# heirloom authorize -n test -i 1.0.0 -a test@test.com -m us-west-2
2012-08-29 20:33:03 -0700 INFO : Authorizing access to artifact.
2012-08-29 20:33:05 -0700 INFO : Authorizing test@test.com to s3://bweaver-heirloom-dev01-us-west-1/test/1.0.0.tar.gz.
2012-08-29 20:33:07 -0700 INFO : Authorizing test@test.com to s3://bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz.
2012-08-29 20:33:09 -0700 INFO : Authorizing test@test.com to s3://bweaver-heirloom-dev01-us-east-1/test/1.0.0.tar.gz.
2012-08-29 20:33:10 -0700 INFO : Authorization complete.
```

And can be destroyed:

```
# heirloom destroy -n test -i 1.0.0 -m us-west-2
2012-08-29 20:22:37 -0700 INFO : Destroying test - 1.0.0
2012-08-29 20:22:38 -0700 INFO : Destroying 's3://bweaver-heirloom-dev01-us-west-1/test/1.0.0.tar.gz'.
2012-08-29 20:22:39 -0700 INFO : Destroying 's3://bweaver-heirloom-dev01-us-west-2/test/1.0.0.tar.gz'.
2012-08-29 20:22:41 -0700 INFO : Destroying 's3://bweaver-heirloom-dev01-us-east-1/test/1.0.0.tar.gz'.
2012-08-29 20:22:46 -0700 INFO : Domain heirloom_test empty. Destroying.
2012-08-29 20:22:47 -0700 INFO : Destroy complete.
```
