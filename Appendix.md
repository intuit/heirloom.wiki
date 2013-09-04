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