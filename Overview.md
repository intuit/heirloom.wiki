Heirloom is designed to solve the problem, how do I securely and reliably transfer my data to dynamically created AWS EC2 instances in the cloud across multiple regions and account?

# Features

* Support public and private data.
* Support multiple AWS accounts autorization across accounts.
* Support setting arbitrary metadata about archives.
* Support serving both metadata and files across regions.

# Heirlooms

* Heirlooms contain data which is stored in S3 with associated metadata in SimpleDB.
* Multi regions can be specified.

# Metadata

* Metadata is stored in SimpleDB.
* Metadata can also include arbitrary data about instances (Test Status, etc).
* Locations of data files are recorded in metadata.
