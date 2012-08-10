Data files are stored in S3.  Heirloom is designed to support multiple regions.

For example, we can create an archive version **v0.0.1** of a project named **red** and upload it to all us regions into a S3 bucket prefixed with **blue** and appended by the region name.

For example:

```
heirloom build -b \blue -i v0.0.1 -n red -r us-west-1 -r us-west-2 -r us-east-1
```

This will compress all files in the current working directory and upload it as illustrated below:

![Heirloom Example](images/heirloom01.png)
