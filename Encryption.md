Heirloom supports encrypting file on upload.  Currently Heirloom supports symmetric AES256 encryption via GPG.  We selected GPG to allow for the download and decryption of files outside of Heirloom.

When an engineer enters a secret via **(-s or --secret-file)** when doing an upload, the tar.gz file is encrypted using the following GPG command before being upload:

```
gpg --batch --yes -c --cipher-algo AES256 --passphrase SECRET --output OUTPUT INPUT
```

For example:

```
# heirloom upload -d /tmp/test -n dev_heirloom -i v1.0.0 -s password
2012-12-12 13:07:02 -0800 INFO : Archiving with: `cd /tmp/test && tar czf /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-83292
-1wepg1v 'file'`
2012-12-12 13:07:02 -0800 INFO : Secret provided. Encrypting.
2012-12-12 13:07:02 -0800 INFO : Encrypting with: 'gpg --batch --yes -c --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/66/qpjyz3gn5db
7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.enc20121212-83292-aud5m9 /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-83292-1wepg1v 2>&
1'
2012-12-12 13:07:02 -0800 INFO : Adding entry v1.0.0.
2012-12-12 13:07:03 -0800 INFO : Uploading s3://intu-dev-us-east-1/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-12 13:07:05 -0800 INFO : Uploading s3://intu-dev-us-west-2/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-12 13:07:07 -0800 INFO : Uploading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-12 13:07:08 -0800 INFO : Upload complete.
```

This file can then be downloaded and decrypted using Heirloom:

```
# heirloom download -o /tmp/test -n dev_heirloom -i v1.0.0 -s password
2012-12-12 13:20:04 -0800 INFO : Downloading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg from us-west-1.
2012-12-12 13:20:05 -0800 INFO : Secret provided. Decrypting with: 'gpg --batch --yes --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/
66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-83933-1y2djz5 /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.gpg20121212-83
933-ut840y 2>&1'
2012-12-12 13:20:05 -0800 INFO : Writing Heirloom to '/tmp/test/v1.0.0.tar.gz'.
2012-12-12 13:20:05 -0800 INFO : Download complete.
```

Or they can be downloaded and decrypted using your favorite S3 tools and GPG.

```
# heirloom show -n dev_heirloom -i v1.0.0 -a
id                  : v1.0.0
encrypted           : true
built_at            : 2012-12-12T21:07:02Z
built_by            : bweaver@SDGL104689e7a.local
us-east-1-s3-url    : s3://intu-dev-us-east-1/dev_heirloom/v1.0.0.tar.gz.gpg
us-east-1-http-url  : http://s3.amazonaws.com/intu-dev-us-east-1/dev_heirloom/v1.0.0.tar.gz.gpg
us-east-1-https-url : https://s3.amazonaws.com/intu-dev-us-east-1/dev_heirloom/v1.0.0.tar.gz.gpg
us-west-2-s3-url    : s3://intu-dev-us-west-2/dev_heirloom/v1.0.0.tar.gz.gpg
us-west-2-http-url  : http://s3-us-west-2.amazonaws.com/intu-dev-us-west-2/dev_heirloom/v1.0.0.tar.gz.gpg
us-west-2-https-url : https://s3-us-west-2.amazonaws.com/intu-dev-us-west-2/dev_heirloom/v1.0.0.tar.gz.gpg
us-west-1-s3-url    : s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg
us-west-1-http-url  : http://s3-us-west-1.amazonaws.com/intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg
us-west-1-https-url : https://s3-us-west-1.amazonaws.com/intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg
bucket_prefix       : intu-dev

# s3cmd -c /var/tmp/s3cfg get s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg .
s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg -> ./v1.0.0.tar.gz.gpg  [1 of 1]
 363 of 363   100% in    0s     2.53 kB/s  done

# gpg --passphrase password v1.0.0.tar.gz.gpg
gpg: AES256 encrypted data
gpg: encrypted with 1 passphrase

# file v1.0.0.tar.gz
v1.0.0.tar.gz: gzip compressed data, from Unix, last modified: Wed Dec 12 13:07:02 2012
```

Key Rotation
============

Keys can be manually rotated by downloading and re-uploading the file with a new secret key.

```
# heirloom download -n dev_heirloom -i v1.0.0 -s password -o /tmp/scratch
2012-12-21 08:02:17 -0800 INFO : Downloading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg from us-west-1.
2012-12-21 08:02:19 -0800 INFO : Secret provided. Decrypting with: 'gpg --batch --yes --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121221-24615-jmgoiy /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.gpg20121221-24615-1ryo39n 2>&1'
2012-12-21 08:02:19 -0800 INFO : Writing Heirloom to '/tmp/scratch/v1.0.0.tar.gz'.
2012-12-21 08:02:19 -0800 INFO : Download complete.

# heirloom upload -n dev_heirloom -i v1.0.0 -s new_password -d /tmp/scratch
2012-12-21 08:02:59 -0800 INFO : Destroying dev_heirloom v1.0.0
2012-12-21 08:03:17 -0800 INFO : Archiving with: `cd /tmp/scratch && tar czf /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121221-24682-1jvpg7z 'v1.0.0.tar.gz'`
2012-12-21 08:03:17 -0800 INFO : Secret provided. Encrypting.
2012-12-21 08:03:17 -0800 INFO : Encrypting with: 'gpg --batch --yes -c --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.enc20121221-24682-8g722o /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121221-24682-1jvpg7z 2>&1'
2012-12-21 08:03:17 -0800 INFO : Adding entry v1.0.0.
2012-12-21 08:03:19 -0800 INFO : Uploading s3://intu-dev-us-east-1/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-21 08:03:24 -0800 INFO : Uploading s3://intu-dev-us-west-2/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-21 08:03:29 -0800 INFO : Uploading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-21 08:03:34 -0800 INFO : Upload complete.

```

There is also a **rotate** command which will perform the above download -> decrypt -> re-encrypt -> upload for you.  For more information, run

    heirloom rotate -h