Appendix
========

Proxy Support
-------------

Heirloom supports accessing AWS API endpoints through a proxy.  This can be set via the **http_proxy** and **https_proxy** variables.

```
export http_proxy=http://1.2.3.4:80
export https_proxy=http://1.2.3.4:80
```

For more information on setting the proxy, see the [excon](https://github.com/geemus/excon) documentation.

Alternate Config
================

By default, heirloom will load **.heirloom.yml** from your home directory.

You can specify an alternate config file by setting the HEIRLOOM_CONFIG_FILE
environment variable

```
export HEIRLOOM_CONFIG_FILE="~/special_config.yml"
```