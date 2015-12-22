Heirloom was built so that Heirlooms could be downloaded by clients who do not have access to the SimpleDB:

Assuming we uploaded an Heirloom using the following:

```
# heirloom upload -d /tmp/test -n dev_heirloom -i v1.0.0 -s password
2012-12-12 13:41:48 -0800 INFO : Destroying dev_heirloom v1.0.0
2012-12-12 13:41:54 -0800 INFO : Archiving with: `cd /tmp/test && tar czf /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-84670
-wvzywq 'file' 'v1.0.0.tar.gz' 'v1.0.0.tar.gz.gpg'`
2012-12-12 13:41:54 -0800 INFO : Secret provided. Encrypting.
2012-12-12 13:41:54 -0800 INFO : Encrypting with: 'gpg --batch --yes -c --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/66/qpjyz3gn5db
7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.enc20121212-84670-f91y6l /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-84670-wvzywq 2>&1
'
2012-12-12 13:41:54 -0800 INFO : Adding entry v1.0.0.
2012-12-12 13:41:56 -0800 INFO : Uploading s3://intu-dev-us-east-1/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-12 13:41:57 -0800 INFO : Uploading s3://intu-dev-us-west-2/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-12 13:41:59 -0800 INFO : Uploading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg
2012-12-12 13:42:01 -0800 INFO : Upload complete.
```

We can download the file from AWS account which has access to the SimpleDB metadata with the following command:

```
# heirloom download -o /tmp/test -n dev_heirloom -i v1.0.0 -s password
2012-12-12 13:42:58 -0800 INFO : Downloading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg from us-west-1.
2012-12-12 13:42:59 -0800 INFO : Secret provided. Decrypting with: 'gpg --batch --yes --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/
66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-84706-fme6ks /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.gpg20121212-847
06-1bfnb6i 2>&1'
2012-12-12 13:42:59 -0800 INFO : Writing Heirloom to '/tmp/test/v1.0.0.tar.gz'.
2012-12-12 13:42:59 -0800 INFO : Download complete.
```

You can authorize another account to download an Heirloom, for example:

```
# heirloom authorize -n dev_heirloom -i v1.0.0 -a brett@example.com
2012-12-12 14:52:50 -0800 INFO : Authorizing brett@example.com.
2012-12-12 14:52:58 -0800 INFO : Authorization complete.
```

You can then download with credentials from the account **brett@example.com**, however you will also need to specify the **Bucket Prefix**.

```
# heirloom download -o /tmp -n dev_heirloom -i v1.0.0 -b intu-dev -s password
2012-12-12 14:55:28 -0800 INFO : Downloading s3://intu-dev-us-west-1/dev_heirloom/v1.0.0.tar.gz.gpg from us-west-1.
2012-12-12 14:55:28 -0800 INFO : Secret provided. Decrypting with: 'gpg --batch --yes --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/
66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-89115-fu85 /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.gpg20121212-89115
-1siu6my 2>&1'
2012-12-12 14:55:28 -0800 INFO : Writing Heirloom to '/tmp/v1.0.0.tar.gz'.
2012-12-12 14:55:28 -0800 INFO : Download complete.
```

You can download it from any region where the Heirloom has been uploaded.

```
# heirloom download -o /tmp -n dev_heirloom -i v1.0.0 -b intu-dev -s password -r us-west-2
2012-12-12 14:59:05 -0800 INFO : Downloading s3://intu-dev-us-west-2/dev_heirloom/v1.0.0.tar.gz.gpg from us-west-2.
2012-12-12 14:59:06 -0800 INFO : Secret provided. Decrypting with: 'gpg --batch --yes --cipher-algo AES256 --passphrase XXXXXXXX --output /var/folders/
66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz20121212-89187-qyb31d /var/folders/66/qpjyz3gn5db7qq4w_4xfz85hrtyt7v/T/archive.tar.gz.gpg20121212-891
87-14x6vpv 2>&1'
2012-12-12 14:59:06 -0800 INFO : Writing Heirloom to '/tmp/v1.0.0.tar.gz'.
2012-12-12 14:59:06 -0800 INFO : Download complete.
```