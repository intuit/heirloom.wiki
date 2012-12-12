Heirloom is designed to solve the problem, how do I securely and reliably transfer my data to dynamically created AWS EC2 instances in the cloud across multiple regions and account?

# Features

* Support public and private data. Heirlooms can be set read only by the owner, authorized to other accounts or made public.
* Support authorizing multiple accounts to access archives.
* Support setting arbitrary metadata about archives.
* Support serving both metadata and files across multiple AWS regions.

# Data

* Heirlooms contain data which is stored in S3 with associated metadata in SimpleDB.
* Multi regions can be specified.
* For more information see the **[Data](https://github.com/intuit/heirloom/wiki/Data)** section.

# Metadata

* Metadata is stored in SimpleDB.
* Metadata can also include arbitrary data about instances (Test Status, etc).
* Locations of data files are recorded in metadata.
* For more information see the **[Metadata](https://github.com/intuit/heirloom/wiki/Metadata)** section.

# Downloading

* Heirlooms can be downloaded and decrypted with Heirloom or any S3 tool.
* Downloads can then be decrypted with either Heirloom or directly with GPG.
* For more information see the **[Downloading](https://github.com/intuit/heirloom/wiki/Downloading)** section.

# Encryption

* Heirloom supports symmetric AES encryption using GPG.
* For more information see the **[Encryption](https://github.com/intuit/heirloom/wiki/Encryption)** section.
