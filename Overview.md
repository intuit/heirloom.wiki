Heirloom is designed to solve the problem, how do I securely and reliably transfer my data to dynamically created AWS EC2 instances in the cloud across multiple AWS regions and accounts?

# Features

* Supports setting arbitrary metadata for individual archives.
* Supports serving both metadata and files across multiple AWS regions.
* Supports public and private data. Heirlooms can be set read only by the owner, authorized to other accounts or made public.
* Supports authorizing multiple accounts to access archives.
* Consistent naming of buckets, folders and archives across regions.

# Data

* Heirlooms contain data which is stored in S3 with associated metadata stored in SimpleDB.
* Multiple regions can be specified for S3 data.
* Metadata region can be specified (replication of SimpleDB metadata across regions must be handled outside heirloom).
* For more information see the **[Data](https://github.com/intuit/heirloom/wiki/Data)** section.

# Metadata

* Metadata is stored in SimpleDB.
* Metadata can also include arbitrary data about instances (Test Status, QA Approval, etc).
* Locations of data stored in S3 is recorded in metadata.
* For more information see the **[Metadata](https://github.com/intuit/heirloom/wiki/Metadata)** section.

# Downloading

* Heirlooms can be downloaded with Heirloom or any S3 tool.
* Downloads can then be decrypted with either Heirloom or directly with GPG.
* For more information see the **[Downloading](https://github.com/intuit/heirloom/wiki/Downloading)** section.

# Encryption

* Heirloom supports symmetric AES encryption using GPG.
* Heirloom supports manual key rotation.
* For more information see the **[Encryption](https://github.com/intuit/heirloom/wiki/Encryption)** section.

# Get Started!

* See the **[getting started](https://github.com/intuit/heirloom/wiki/GettingStarted)** page
