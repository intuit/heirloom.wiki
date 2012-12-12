Heirloom supports encrypting file on upload.  Currently Heirloom supports symmetric AES256 encryption via GPG.  We selected GPG to allow for the download and decryption of files outside of Heirloom.

When an engineer enters a secret (-s or --secret-file) when doing an upload, the tar.gz file is encrypted using the following GPG command before being upload:

**gpg --batch --yes -c --cipher-algo AES256 --passphrase SECRET --output OUTPUT INPUT**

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
heirloom download -o /tmp/test -n dev_heirloom -i v1.0.0 -s password
2012-12-12 13:20:04 -0800 INFO : Downloading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg from us-west-1.
2012-12-12 13:20:05 -0800 INFO : Secret provided. Decrypting with: 'gpg --batch --yes --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/
66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-83933-1y2djz5 /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.gpg20121212-83
933-ut840y 2>&1'
2012-12-12 13:20:05 -0800 INFO : Writing Heirloom to '/tmp/test/v1.0.0.tar.gz'.
2012-12-12 13:20:05 -0800 INFO : Download complete.
```

Or they can be downloaded and decrypted using your favorite S3 tools and GPG.

```
bweaver in /tmp ( 13:24:32 )
# s3cmd -c /var/tmp/s3cfg get s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg .
s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg -> ./v1.0.0.tar.gz.gpg  [1 of 1]
 363 of 363   100% in    0s     2.53 kB/s  done

bweaver in /tmp ( 13:24:34 )
# gpg --passphrase password v1.0.0.tar.gz.gpg
gpg: AES256 encrypted data
gpg: encrypted with 1 passphrase
```